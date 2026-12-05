# Computer Network - Chapter 11. Checksum & Server-Client

> **강의**: 한양대학교 공학대학원 컴퓨터공학 (한영진 교수님)  
> **원본 자료**: `chap11. Checksum_Server_Client.pdf`, `EchoClient.txt`, `EchoServer.txt`, `MultiThreadEchoServer.txt`  
> **이전 장**: [10장. Wireshark 1](./10-wireshark-1.md) · **다음 장**: [12장. Wireshark 2](./12-wireshark-2.md)

---

## 📌 목차

- [1. 체크섬(Checksum)의 원리와 계산](#1-체크섬checksum의-원리와-계산)
  - [1.1 체크섬의 정의](#11-체크섬의-정의)
  - [1.2 16비트 인터넷 체크섬(Internet Checksum) 계산 과정](#12-16비트-인터넷-체크섬internet-checksum-계산-과정)
  - [1.3 Checksum Calculation Simulation (7과 5 풀이)](#13-checksum-calculation-simulation-7과-5-풀이)
- [2. Java TCP 소켓 프로그래밍 — EchoServer & EchoClient](#2-java-tcp-소켓-프로그래밍--echoserver--echoclient)
  - [2.1 단일 스레드 서버 (`EchoServer.java`)](#21-단일-스레드-서버-echoserverjava)
  - [2.2 클라이언트 (`EchoClient.java`)](#22-클라이언트-echoclientjava)
  - [2.3 단일 스레드 서버의 한계 (응답 없음 현상)](#23-단일-스레드-서버의-한계-응답-없음-현상)
- [3. 다중 접속 처리 — MultiThreadEchoServer](#3-다중-접속-처리--multithreadechoserver)
  - [3.1 멀티스레드 서버 코드 (`MultiThreadEchoServer.java`)](#31-멀티스레드-서버-코드-multithreadechoserverjava)
  - [3.2 단일 스레드 서버 vs 멀티스레드 서버 비교](#32-단일-스레드-서버-vs-멀티스레드-서버-비교)
- [핵심 요약](#핵심-요약)
- [셀프 체크 퀴즈](#셀프-체크-퀴즈)

---

## 1. 체크섬(Checksum)의 원리와 계산

### 1.1 체크섬의 정의

**체크섬(Checksum)** 은 네트워크 전송 과정에서 데이터의 **무결성(Integrity)** 을 확인하기 위해 사용하는 간단하고 빠른 에러 검출(Error Detection) 방법이다.

- **송신 측(Sender)**: 전송할 데이터의 비트들을 일정 단위로 더해 특정 값(체크섬)을 생성하여 패킷 헤더에 함께 실어 보낸다.
- **수신 측(Receiver)**: 수신한 데이터(체크섬 포함)에 대해 동일한 덧셈 연산을 수행하여 값이 일치하는지(모든 비트가 `1` 인지) 확인한다.
- 예시: 원래 값 `0010` + 보충값 `1101` = `1111` (정상 ✓)

### 1.2 16비트 인터넷 체크섬(Internet Checksum) 계산 과정

IPv4, TCP, UDP 등 인터넷 프로토콜에서는 **16비트 단위의 1의 보수 합(1's Complement Sum)** 을 사용한다.

$$\text{Checksum} = \sim \left( \sum \text{Data}_{\text{unit}} \pmod{2^{16} - 1} \right)$$

#### 송신 측 (Sender)
1. 전송할 데이터를 **16비트 단위** 로 나눈다.
2. 모든 16비트 단어를 합산한다. 이때 16비트를 넘어가는 **캐리(Carry)** 가 발생하면 버리지 않고 최하위 비트(LSB)에 다시 더한다(**End-around carry**).
3. 최종 합계에 **1의 보수(1's Complement, 모든 비트 반전: `0 ↔ 1`)** 를 취해 체크섬 필드에 삽입하여 전송한다.

#### 수신 측 (Receiver)
1. 수신한 모든 데이터(송신 측이 보낸 **체크섬 포함**)를 다시 16비트 단위로 모두 합산한다(End-around carry 동일 적용).
2. 송신 측이 보낸 체크섬(반전된 보충값)과 수신 측이 계산한 데이터 합계를 더했을 때 **모든 비트가 `1`** (`0xFFFF`, 즉 16진수 `ffff`)이 되는지 확인한다.
   - 예: 원래 값 `1010` + 정반대 값 `0101` = `1111` → 중간에 변한 비트가 없으므로 **"에러 없음"** 판정.
   - 합산 결과에 **`0` 이 하나라도 포함** 되어 있으면 전송 중 에러가 발생한 것으로 간주한다.

### 1.3 Checksum Calculation Simulation (7과 5 풀이)

> 📝 **수업 메모**: (슬라이드 p.6 실습 문제)  
> "송신자가 숫자 `7(0b111)` 과 `5(0b101)` 를 보낸다고 가정했을 때 수식으로 계산하라." — 슬라이드에는 풀이 영역이 비어 있어 수업 중 직접 손으로 계산해 보는 핵심 예제이다. 비트 폭(3비트 vs 4비트 vs 16비트)에 따라 캐리 발생 여부를 정확히 구분해 두자.

#### ① 3비트 단위 계산 ($\bmod (2^3 - 1) = \bmod 7$, End-around carry 발생)

- **Sender (체크섬 생성)**:
  1. 데이터 합산: `111` (7) + `101` (5) = `1100` (12)
  2. **End-around carry** 적용 (3비트 초과 캐리 `1` 을 하위에 더함):
     - `100` + `1` = **`101`** (5) — 실제로 $12 \bmod 7 = 5$ 와 동일하다.
  3. **1의 보수(비트 반전)**:
     - $\sim \texttt{101}_2$ = **`010`** (2) → 체크섬 = `010`
  4. 전송 패킷: 데이터 `111`, `101` + 체크섬 `010`

- **Receiver (무결성 검사)**:
  1. 수신 데이터와 체크섬 모두 합산: `111` + `101` + `010`
  2. 앞 두 수의 1의 보수 합: `111` + `101` = `1100` → End-around carry → `101`
  3. 체크섬 합산: `101` + `010` = **`111`**
  4. **판정**: 모든 비트가 `1` (`111`)이므로 **"에러 없음"**!

#### ② 4비트 / 16비트 단위 계산 (캐리 미발생)

| 비트 폭 | 데이터 합산 (Sender) | 1의 보수 체크섬 (Sender) | 수신 측 전체 합산 (Receiver) | 판정 |
| :--- | :--- | :--- | :--- | :--- |
| **4비트** ($\bmod 15$) | `0111` (7) + `0101` (5) = `1100` (12) | `~1100` = **`0011`** (3) | `1100` + `0011` = **`1111`** | 모든 비트 `1` → 에러 없음 |
| **16비트** ($\bmod 65535$) | `0x0007` + `0x0005` = `0x000C` (12) | `~0x000C` = **`0xFFF3`** | `0x000C` + `0xFFF3` = **`0xFFFF`** | 모든 비트 `1` → 에러 없음 |

---

## 2. Java TCP 소켓 프로그래밍 — EchoServer & EchoClient

TCP 기반의 **Echo 서버-클라이언트** 는 클라이언트가 보낸 문자열 메시지를 서버가 그대로 받아 `"Echo: "` 를 붙여 되돌려 보내는 가장 기본적인 네트워크 프로그래밍 예제이다.

### 2.1 단일 스레드 서버 (`EchoServer.java`)

> 📝 **수업 메모**: (슬라이드 p.8 빨간색 박스/밑줄 강조)  
> `EchoServer` 클래스에서 **`ServerSocket(port)`**, **`[Listen]` 대기 상태**, **`serverSocket.accept()`** 호출 지점이 핵심 흐름으로 강조되었다.

```java
package network;

import java.io.*;
import java.net.*;

public class EchoServer {
    public static void main(String[] args) {
        int port = 9999; 
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("서버: [Listen] 포트 " + port + "에서 대기 중...");

            while (true) {
                // accept(): 클라이언트 접속 승인
                try (Socket clientSocket = serverSocket.accept();
                     BufferedReader in = new BufferedReader(new InputStreamReader(clientSocket.getInputStream()));
                     PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true)) {

                    System.out.println("서버: [Accept] 클라이언트 연결됨: " + clientSocket.getInetAddress());

                    String inputLine;
                    while ((inputLine = in.readLine()) != null) {
                        System.out.println("서버 수신: " + inputLine);
                        out.println("Echo: " + inputLine); // 클라이언트에게 다시 보냄
                    }
                }
            }
        } catch (IOException e) {
            e.printStackTrace();
        } 
    }
}
```

#### 핵심 라인별 해설

| 라인 | 코드 | 동작 설명 |
| :--- | :--- | :--- |
| **9** | `new ServerSocket(port)` | TCP `9999` 번 포트를 바인딩하고 클라이언트 연결 요청을 받을 준비(**Listen 상태**)를 한다. `try-with-resources` 로 종료 시 자동 `close()` 된다. |
| **12** | `while (true)` | 서버가 한 클라이언트와의 통신이 끝난 뒤에도 종료되지 않고 다음 클라이언트를 계속 받기 위한 무한 루프이다. |
| **14** | `serverSocket.accept()` | 클라이언트가 TCP 연결을 요청할 때까지 **블로킹(Blocking)** 상태로 대기하다가, 접속이 승인되면 해당 클라이언트와 전용 통신할 `Socket` 객체를 반환한다. |
| **15** | `BufferedReader in = ...` | 클라이언트로부터 들어오는 바이트 스트림(`InputStream`)을 문자 스트림(`InputStreamReader`)으로 변환하고, 한 줄 단위(`readLine()`)로 효율적으로 읽기 위해 감싼다. |
| **16** | `PrintWriter out = new PrintWriter(..., true)` | 클라이언트에게 문자열을 전송할 출력 스트림이다. 두 번째 인자 `true` 는 **`autoFlush`** 옵션으로, `println()` 호출 시 버퍼를 즉시 비워 네트워크로 전송한다. |
| **21 ~ 24** | `while ((inputLine = in.readLine()) != null)` | 클라이언트가 연결을 끊을 때(`null` 반환)까지 한 줄씩 메시지를 읽고 `"Echo: " + inputLine` 을 응답한다. |

- **실행 결과 (RESULT)**:
  ```text
  서버: [Listen] 포트 9999에서 대기 중...
  서버: [Accept] 클라이언트 연결됨: /172.16.5.56
  ```

### 2.2 클라이언트 (`EchoClient.java`)

```java
package network;

import java.io.*;
import java.net.*;

public class EchoClient {
    public static void main(String[] args) {
        String host = "172.16.4.47"; // 로컬 테스트 (슬라이드 예시: "172.16.5.56")
        int port = 9999;

        try (Socket socket = new Socket(host, port);
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             BufferedReader stdIn = new BufferedReader(new InputStreamReader(System.in))) {

            System.out.println("클라이언트: [Connect] 서버에 연결되었습니다.");
            
            String userInput;
            System.out.print("메시지 입력: ");
            while ((userInput = stdIn.readLine()) != null) {
                out.println(userInput);
                System.out.println("서버 응답: " + in.readLine());
                System.out.print("메시지 입력: ");
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

#### 핵심 라인별 해설

| 라인 | 코드 | 동작 설명 |
| :--- | :--- | :--- |
| **8 ~ 9** | `host`, `port` | 접속할 서버의 IP 주소(`172.16.4.47` 또는 로컬 테스트 시 `127.0.0.1`)와 포트 번호(`9999`)를 지정한다. |
| **11** | `new Socket(host, port)` | 서버로 **TCP 3-Way Handshake** 를 시도하여 연결(**Connect**)을 수립한다. |
| **12 ~ 13** | `out`, `in` | 서버로 메시지를 보낼 `PrintWriter` (`autoFlush = true`)와 서버의 Echo 응답을 읽을 `BufferedReader` 를 생성한다. |
| **14** | `BufferedReader stdIn = ...` | 사용자의 키보드 입력(`System.in`)을 한 줄씩 읽기 위한 표준 입력 스트림이다. |
| **20 ~ 23** | `out.println(userInput)` / `in.readLine()` | 키보드로 입력한 문자열을 서버로 전송하고, 서버가 응답을 보낼 때까지 `in.readLine()` 에서 블로킹 대기한 뒤 화면에 출력한다. |

### 2.3 단일 스레드 서버의 한계 (응답 없음 현상)

단일 스레드 `EchoServer` 에 **두 번째 클라이언트** 가 동시에 접속하여 메시지를 보내면 다음과 같은 문제가 발생한다.

```text
클라이언트: [Connect] 서버에 연결되었습니다.
메시지 입력: 안녕
왜 서버가 대답이 없지?
??
```

- **원인 분석**:
  1. TCP 연결 자체(`Connect`)는 OS 커널의 **백로그(Backlog) 대기 큐** 에서 3-Way Handshake가 완료되기 때문에 두 번째 클라이언트 화면에도 `"서버에 연결되었습니다."` 가 출력된다.
  2. 그러나 `EchoServer` 의 메인 스레드 1개가 **첫 번째 클라이언트의 `while ((inputLine = in.readLine()) != null)` 루프에 묶여(Blocking)** 있으므로, 바깥쪽 루프로 빠져나와 두 번째 클라이언트를 위한 `serverSocket.accept()` 를 호출할 수 없다.
  3. 결과적으로 첫 번째 클라이언트가 연결을 종료하기 전까지 두 번째 클라이언트는 영원히 응답을 받지 못한다.

---

## 3. 다중 접속 처리 — MultiThreadEchoServer

단일 스레드 서버의 블로킹 한계를 해결하려면, 메인 스레드는 오직 **`accept()` 로 새 손님을 맞이하는 역할** 만 전담하고, 실제 대화(입출력)는 **클라이언트마다 별도의 작업 스레드(Worker Thread)** 에 위임해야 한다.

### 3.1 멀티스레드 서버 코드 (`MultiThreadEchoServer.java`)

> 📝 **수업 메모**: (슬라이드 p.12 빨간색 박스/밑줄 강조)  
> **`MultiThreadEchoServer`** 클래스에서 `"서버: 다중 접속 대기 중"`, **`// 전담 직원(Thread)에게 대화를 맡기고 서버는 바로 다음 손님을 기다리러 갑니다.`**, 그리고 `out.println("Echo: " + inputLine);` 부분이 핵심 포인트로 강조되었다.

```java
package network;

import java.io.*;
import java.net.*;

public class MultiThreadEchoServer {
    public static void main(String[] args) {
        int port = 9999;
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("서버: 다중 접속 대기 중 (포트 " + port + ")...");

            while (true) {
                Socket clientSocket = serverSocket.accept(); // 여기서 손님을 맞이하고
                System.out.println("서버: 새 클라이언트 연결됨: " + clientSocket.getInetAddress());
                
                // 전담 직원(Thread)에게 대화를 맡기고 서버는 바로 다음 손님을 기다리러 갑니다.
                new Thread(() -> handleClient(clientSocket)).start();
            }
        } catch (IOException e) {
            e.printStackTrace();
        }
    }

    private static void handleClient(Socket socket) {
        try (socket;
             BufferedReader in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
             PrintWriter out = new PrintWriter(socket.getOutputStream(), true)) {
            
            String inputLine;
            while ((inputLine = in.readLine()) != null) {
                System.out.println("수신 메세지: " + inputLine);
                out.println("Echo: " + inputLine);
            }
        } catch (IOException e) {
            System.out.println("클라이언트 연결 종료");
        }
    }
}
```

#### 핵심 라인별 해설

| 라인 | 코드 | 동작 설명 |
| :--- | :--- | :--- |
| **13** | `Socket clientSocket = serverSocket.accept();` | 메인 스레드는 클라이언트 접속을 수락하여 `clientSocket` 을 얻는다. 이때 `try-with-resources` 로 감싸지 않고 작업 스레드로 넘겨야 메인 루프가 소켓을 바로 닫지 않는다. |
| **17** | `new Thread(() -> handleClient(clientSocket)).start();` | 람다 표현식으로 새 `Thread` 를 생성하고 `.start()` 로 실행한다. 메인 스레드는 대화를 기다리지 않고 즉시 다음 `while (true)` 반복으로 돌아가 `accept()` 를 호출한다. |
| **24 ~ 27** | `try (socket; BufferedReader in = ...; PrintWriter out = ...)` | Java 9부터 지원되는 향상된 `try-with-resources` 문법으로, 해당 클라이언트와의 통신이 끝나거나 예외가 발생하면 `socket` 과 입출력 스트림을 자동으로 안전하게 닫는다. |
| **30 ~ 33** | `while ((inputLine = in.readLine()) != null)` | 각 클라이언트 전담 스레드가 독립적으로 메시지를 읽고 `"Echo: " + inputLine` 을 반환한다. |
| **34 ~ 36** | `catch (IOException e)` | 클라이언트가 강제 종료 등으로 연결을 끊었을 때 서버 전체가 죽지 않고 해당 스레드만 `"클라이언트 연결 종료"` 를 출력하며 안전하게 마무리된다. |

- **실행 결과 (RESULT)**:
  ```text
  클라이언트: [Connect] 서버에 연결되었습니다.
  메시지 입력: hello
  서버 응답: Echo: hello
  메시지 입력: 난 컴퓨터 네트워크야! 반갑다~
  서버 응답: Echo: 난 컴퓨터 네트워크야! 반갑다~
  ```

### 3.2 단일 스레드 서버 vs 멀티스레드 서버 비교

| 비교 항목 | `EchoServer` (단일 스레드) | `MultiThreadEchoServer` (멀티스레드) |
| :--- | :--- | :--- |
| **동시 접속 처리** | 불가능 (1명씩 순차 처리) | 가능 (클라이언트 수만큼 스레드 동시 처리) |
| **메인 스레드 역할** | `accept()` + 클라이언트와 `readLine()` 대화까지 모두 수행 | 오직 `accept()` 로 연결 수락 및 스레드 생성만 담당 |
| **소켓 해제 시점** | 메인 루프 안쪽 `try-with-resources` 종료 시 | 각 작업 스레드(`handleClient`)의 `try (socket; ...)` 종료 시 |
| **2번째 클라이언트 동작** | 1번째 클라이언트 종료 전까지 응답 없음 (블로킹) | 즉시 독립 스레드가 배정되어 정상적으로 Echo 응답 수신 |

---

## 핵심 요약

1. **인터넷 체크섬(Internet Checksum)**: 데이터를 16비트 단위로 합산(캐리 발생 시 **End-around carry**)한 뒤 **1의 보수(비트 반전)** 를 취해 전송하며, 수신 측은 체크섬을 포함해 모두 더했을 때 **모든 비트가 `1`** (`0xFFFF`)이면 에러 없음으로 판정한다.
2. **체크섬 수식**: $\text{Checksum} = \sim (\sum \text{Data}_{\text{unit}} \pmod{2^{16} - 1})$.
3. **TCP Echo 통신 흐름**: 서버는 `ServerSocket(port)` 으로 Listen 후 `accept()` 로 연결을 수락하고, 클라이언트는 `new Socket(host, port)` 로 Connect한다. `PrintWriter(..., true)` 의 `autoFlush` 옵션 덕분에 `println()` 즉시 전송된다.
4. **단일 스레드 서버의 한계**: 메인 스레드가 첫 번째 클라이언트의 `in.readLine()` 루프에 블로킹되므로 두 번째 클라이언트는 연결만 되고 응답을 받지 못한다.
5. **멀티스레드 서버 해결책**: `accept()` 직후 `new Thread(() -> handleClient(clientSocket)).start()` 로 전담 스레드에 대화를 위임하면 메인 스레드가 곧바로 다음 클라이언트를 받을 수 있다.

---

## 셀프 체크 퀴즈

<details>
<summary>Q1. 송신자가 3비트 단위(mod 7)로 데이터 <code>7(111)</code> 과 <code>5(101)</code> 을 전송할 때, End-around carry를 적용한 체크섬 값과 수신 측 검증 합계는 각각 얼마인가?</summary>

**정답**: 체크섬은 **`010` (2)**, 수신 측 검증 합계는 **`111`** 이다.  
- 합산: `111 + 101 = 1100` → End-around carry 적용: `100 + 1 = 101`  
- 1의 보수: `~101 = 010`  
- 수신 측 검증: `101 + 010 = 111` (모든 비트 `1` → 에러 없음)
</details>

<details>
<summary>Q2. <code>EchoServer</code> 와 <code>EchoClient</code> 코드에서 <code>new PrintWriter(socket.getOutputStream(), true)</code> 의 두 번째 인자 <code>true</code> 는 어떤 역할을 하는가?</summary>

**정답**: **자동 플러시(`autoFlush`) 활성화** 이다.  
`out.println(...)` 을 호출할 때마다 출력 버퍼에 쌓아두지 않고 즉시 네트워크 소켓으로 데이터를 밀어 보내도록 보장한다. 이 옵션이 `false` 이면 `out.flush()` 를 직접 호출하지 않는 한 상대방의 `in.readLine()` 이 무한 대기할 수 있다.
</details>

<details>
<summary>Q3. 단일 스레드 <code>EchoServer</code> 에 두 번째 클라이언트가 접속했을 때, <code>"서버에 연결되었습니다."</code> 메시지는 출력되지만 메시지를 보내도 서버가 대답하지 않는 이유는 무엇인가?</summary>

**정답**: TCP 3-Way Handshake 자체는 OS 커널의 백로그 큐에서 완료되어 `Connect` 가 성공하지만, 서버의 유일한 메인 스레드가 첫 번째 클라이언트의 `in.readLine()` 루프에 블로킹되어 있어 두 번째 클라이언트에 대한 `serverSocket.accept()` 를 호출하지 못하고 있기 때문이다.
</details>

<details>
<summary>Q4. <code>MultiThreadEchoServer</code> 에서 메인 스레드가 <code>accept()</code> 로 얻은 <code>clientSocket</code> 을 <code>main()</code> 의 <code>try-with-resources</code> 에 넣지 않고 <code>handleClient()</code> 내부의 <code>try (socket; ...)</code> 에서 닫는 이유는?</summary>

**정답**: `main()` 의 `while` 루프가 한 바퀴 돌자마자 `clientSocket` 이 닫혀버리면, 막 시작된 작업 스레드가 닫힌 소켓으로 통신을 시도해 `SocketException` 이 발생하기 때문이다. 따라서 소켓의 생명주기를 작업 스레드(`handleClient`)로 넘겨 대화가 끝났을 때 닫히도록 관리한다.
</details>
