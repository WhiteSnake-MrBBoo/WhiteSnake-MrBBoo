<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,45:172554,100:1B56FD&height=235&section=header&text=Automation%20Troublemaker&fontSize=47&fontAlignY=36&animation=fadeIn&fontColor=FFFFFF&desc=FA%20%C2%B7%20Backend%20%C2%B7%20ML%20%C2%B7%20MLOps%20%C2%B7%20AI%20Agent&descSize=19&descAlignY=58" alt="header" />

<a href="https://github.com/WhiteSnake-MrBBoo">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1700&color=38BDF8&center=true&vCenter=true&width=900&lines=%EB%B0%98%EB%B3%B5+%EC%97%85%EB%AC%B4%EB%A5%BC+%EB%B3%B4%EB%A9%B4+%EC%9E%90%EB%8F%99%ED%99%94%EB%B6%80%ED%84%B0+%EC%8B%9C%ED%82%B5%EB%8B%88%EB%8B%A4;PLC+%EC%8B%A0%ED%98%B8%EB%8A%94+Kafka%EB%A1%9C%2C+%EC%9E%90%EC%A3%BC+%EB%AC%BB%EB%8A%94+%EA%B1%B4+Redis%EB%A1%9C;fit%28%29%EC%9D%80+%ED%95%9C+%EC%A4%84%2C+%EC%A0%84%EC%B2%98%EB%A6%AC%EB%8A%94+%EC%82%BC%EB%B0%B1+%EC%A4%84;%EB%AA%A8%EB%8D%B8%EC%9D%80+%EB%B0%B0%ED%8F%AC%ED%95%9C+%EB%82%A0%EB%B6%80%ED%84%B0+%EB%8A%99%EC%8A%B5%EB%8B%88%EB%8B%A4+%E2%86%92+MLOps;%EB%B2%84%EA%B7%B8%EC%99%80+%EC%8B%B8%EC%9A%B0%EC%A7%80+%EC%95%8A%EC%8A%B5%EB%8B%88%EB%8B%A4.+%EB%A1%9C%EA%B7%B8%EB%A1%9C+%EC%9E%90%EB%B0%B1%EB%B0%9B%EC%8A%B5%EB%8B%88%EB%8B%A4." alt="Typing SVG" />
</a>

<br />

# 🐍 WhiteSnake · MrBBoo

### FA Automation · Backend · ML/DL · MLOps · AI Agent

**PLC 신호도 받고, REST 요청도 받고, 이제 Kafka 이벤트도 받습니다.**<br />
**가끔은 버그의 사과도 받습니다.**

현장 설비를 움직이는 `C#`부터
서비스를 지휘하는 `Spring Boot`,
이벤트를 실어 나르는 `Kafka`, 기억력 좋은 `Redis`,
학습하고 · 배포하고 · 또 재학습하는 `ML 모델`,
말은 잘 듣지만 가끔 너무 많이 고치는 `AI Agent`까지 연결합니다.

<br />

<img src="https://img.shields.io/badge/Human-퇴근_희망-22C55E?style=for-the-badge" />
<img src="https://img.shields.io/badge/Server-야근_확정-EF4444?style=for-the-badge" />
<img src="https://img.shields.io/badge/Model-Drift_감시_중-F97316?style=for-the-badge" />
<img src="https://img.shields.io/badge/AI_Agent-일단_시켜봄-8B5CF6?style=for-the-badge" />
<img src="https://img.shields.io/badge/Bug-도주_중-F59E0B?style=for-the-badge" />

</div>

---

```console
$ whoami
mrbboo   # 반복 업무 전문 퇴치사

$ cat role.txt
FA Automation × Backend × ML/DL × MLOps × AI Agent

$ uptime
 up 커피 3잔째,  1 user (사람은 저 하나),  load average: ☕ ☕ ☕
```

---

## 🆕 Patch Notes

```diff
@@ MrBBoo v2.0.0 (2026.12) — 기술 스택 대규모 업데이트 @@

+ [Added]       Kafka             PLC 신호도 이제 토픽으로 받습니다
+ [Added]       Redis             자주 묻는 건 외우고, TTL 지나면 쿨하게 잊습니다
+ [Added]       Machine Learning  "일단 딥러닝"보다 "일단 베이스라인"부터 만듭니다
+ [Added]       scikit-learn      fit()은 한 줄, 전처리는 삼백 줄
+ [Added]       Deep Learning     GPU 팬 소리만 듣고 학습 진행률을 압니다 (거짓말)
+ [Added]       MLOps             모델은 배포한 날부터 늙는다는 걸 알게 됐습니다
+ [Upgraded]    RDBMS             쿼리보다 실행 계획(EXPLAIN)을 먼저 봅니다

! [Breaking]    "자동화 가능할까요?" → 이제 다이어그램과 함께 Kafka 토픽 설계까지 그립니다
- [Deprecated]  "간단한 거죠?"에 바로 "네"라고 대답하는 기능
! [Known Issue] 금요일 오후에만 나타나는 버그 — 여전히 재현 불가, 조사 중
```

---

## 👨‍💻 개발자 소개

```csharp
public sealed class MrBBoo(ILogger<MrBBoo> log) : AutomationEngineer
{
    private int _step;

    public async Task WorkAsync(CancellationToken 퇴근)
    {
        await foreach (var task in Reality.RepetitiveTasksAsync(퇴근))
        {
            if (task.RepeatCount < 3)
            {
                await Human.JustDoItAsync(task);    // "이거 한두 번이면 그냥 하지 뭐"
                continue;
            }

            log.LogInformation("[{Step:000}] 자동화 착수: {Task}", ++_step, task.Name);

            var plan = await AiAgent.DecomposeAsync(task);             // 14단계라더니 27단계
            await Kafka.ProduceAsync("automation.requested", plan);    // 일단 던짐
            await Redis.SetAsync($"task:{task.Id}", "진행중", TimeSpan.FromHours(9)); // TTL = 근무시간
        }
    }

    // 참고: CancellationToken `퇴근`은 아직 한 번도 Cancel된 적이 없습니다.
}
```

반복 작업을 보면 그냥 지나치지 못합니다. 증상은 대략 이렇게 진행됩니다.

```text
반복 1회차 │ "이거 한두 번이면 그냥 하지 뭐."
반복 3회차 │ "잠깐만. 이건 내가 할 일이 아니라 서버가 할 일인데?"
반복 5회차 │ automation-project/ 폴더 생성 완료
반복 7회차 │ Kafka 토픽 3개, Redis 키 12개, 학습된 모델 1개가 생김
반복 9회차 │ 이제 아무도 반복하지 않음. 대신 서버가 야근함.
```

```text
automation-project/
├── device-controller/   # C#      : 장비랑 대화하는 곳
├── backend/             # Spring  : 중간 관리자 사무실
├── ai-service/          # Python  : 똑똑한 척 담당
├── ml-pipeline/         # MLOps   : 모델 어린이집
├── infra/               # Kafka · Redis · Docker : 배관 공사
├── docs/
└── README_이번에는_진짜_최종_v3.md
```

---

## 🧪 개발자 사용 설명서

| 항목     | 상태                                          |
| ------ | ------------------------------------------- |
| 주요 동력원 | 커피, 로그, 이상하게 안 되는 코드                        |
| 선호 업무  | 반복 업무 제거, 시스템 연결, 장애 원인 추적                  |
| 특기     | PLC와 서버 사이에서 통역하기 (v2.0부터 Kafka로 동시통역)       |
| 취미     | 로그에 번호 붙이기, 실행 계획 읽기                        |
| 습관     | 정상 동작해도 로그 한 줄 + 메트릭 하나 더                   |
| 약점     | "간단한 기능 하나만", "정확도 99%면 되는 거죠?"             |
| 천적     | 재현되지 않는 버그, 소리 없이 다가오는 Data Drift            |
| 최종 목표  | 사람은 판단만 하고, 반복은 시스템이 처리하게 만들기               |

> [!WARNING]
> "이거 자동화 가능할까요?"라고 물으면 높은 확률로 아키텍처 다이어그램부터 그리기 시작합니다.
> v2.0부터는 Kafka 토픽 설계와 Redis 키 네이밍 규칙이 번들로 제공됩니다.

---

## 🏭 제가 만드는 것들

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ FA & Industrial Automation

* C# WinForms 설비 제어
* PLC 통신 및 Handshake
* AMR · AGV · RCS 연동
* Serial · TCP/IP · Socket 통신
* 검사기 및 산업용 장비 제어
* 상태 머신 기반 공정 Flow
* 장애 감지 및 자동 재연결
* ESP32 기반 Edge Device

```text
PLC  : 신호 보냄
C#   : 신호 받음
장비 : 움직임
현장 : 왜 안 돼요?
나   : 로그 한 줄만 더 볼게요.
```

</td>
<td width="50%" valign="top">

### 🌐 Backend & RDBMS

* Java 21 · Spring Boot
* REST API 설계
* 서비스 · 도메인 계층 분리
* RDBMS: MariaDB · MySQL · PostgreSQL
* 스키마 설계 · 트랜잭션 · 인덱스
* SQLite 로컬 데이터베이스
* 장비 데이터 수집 및 이력 관리
* Docker · On-Premise Architecture

```text
요청을 받고, 검증하고,
DB에 저장하고, AI를 부르고,
C#에 일을 시키고, 로그를 남깁니다.

즉, 중간 관리자입니다.
(요즘 Kafka라는 부하 직원이 생겼습니다)
```

</td>
</tr>

<tr>
<td width="50%" valign="top">

### ⚡ Event Streaming & Cache

* Apache Kafka 기반 이벤트 아키텍처
* Producer · Consumer · Topic 설계
* Consumer Group 병렬 처리
* 설비 · 검사 이벤트 비동기 연결
* Redis 캐시 · TTL 전략
* 상태값 · 세션 실시간 공유

```text
Kafka : "일단 다 받아 적겠습니다."
Redis : "자주 묻는 건 외웠습니다.
         TTL 지나면 기억 안 납니다."
RDBMS : "진실은 결국 저한테 옵니다."
나    : 셋이 싸우지 않게 정합성 관리
```

</td>
<td width="50%" valign="top">

### 🧠 Machine Learning & Deep Learning

* Python · scikit-learn
* 전처리 · Feature Engineering
* 분류 · 회귀 · 이상 탐지
* Deep Learning 모델 학습 · 튜닝
* YOLO 객체 탐지 · Segmentation
* OpenCV 영상 처리
* OCR · Tesseract
* Flask 기반 추론 API

```python
model.fit(X, y)   # 1줄
# ↑ 이 위에 전처리 300줄 있음

# 딥러닝 전에 베이스라인부터.
# 가끔 RandomForest가 이깁니다.
# 그날은 조용히 GPU를 끕니다.
```

</td>
</tr>

<tr>
<td width="50%" valign="top">

### 🚚 MLOps

* 데이터 → 학습 → 평가 → 배포 파이프라인
* 실험 · 모델 버전 관리
* Docker 기반 모델 서빙
* 추론 지표 · 지연 시간 모니터링
* Data Drift 감지 · 재학습 자동화
* On-Premise 모델 운영

```text
Jupyter  : "정확도 98% 나왔습니다!"
운영 서버 : "...그 모델 누구세요?"
MLOps    : 둘을 화해시키는 일

모델은 배포한 날부터 늙습니다.
```

</td>
<td width="50%" valign="top">

### 🤖 LLM & AI Agent

* OpenAI API · LLM
* RAG · Vector Database
* AI Agent 기반 업무 분해
* Codex 기반 개발 Workflow
* Tool Calling · API Orchestration
* 코드 생성 · 리팩터링 · 리뷰 · 테스트
* 기술 문서 자동화
* Human-in-the-Loop

```text
Agent에게 모든 권한을 주지는 않습니다.

처음엔 문서를, 다음엔 코드를,
마지막엔 Git diff를 확인합니다.

바이브 코딩은 Agent가,
코드 리뷰는 정신 차린 제가.
신뢰는 하지만 git status는 봅니다.
```

</td>
</tr>
</table>

---

## 🧰 Tech Stack

<div align="center">

### Languages · Frameworks

<img src="https://skillicons.dev/icons?i=cs,dotnet,java,spring,py,flask&theme=dark" />

<br />

> `C#`은 장비와 대화하고, `Java`는 시스템을 정리하고, `Python`은 AI를 데려옵니다.

<br />

### Data · Messaging · Cache

<img src="https://skillicons.dev/icons?i=mysql,postgres,sqlite,redis,kafka&theme=dark" />

<br />

<img src="https://img.shields.io/badge/MariaDB-진실의_원천-003545?style=flat-square&logo=mariadb&logoColor=white" />
<img src="https://img.shields.io/badge/Kafka-일단_다_받아_적음-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-TTL_지나면_잊음-DC382D?style=flat-square&logo=redis&logoColor=white" />

<br />

> RDBMS는 진실을 기억하고, Redis는 자주 묻는 걸 외우고, Kafka는 일단 다 받아 적습니다.

<br />

### AI · ML · Vision

<img src="https://skillicons.dev/icons?i=sklearn,opencv&theme=dark" />

<br />

<img src="https://img.shields.io/badge/Machine_Learning-일단_베이스라인부터-10B981?style=flat-square" />
<img src="https://img.shields.io/badge/scikit--learn-fit()은_한_줄-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Deep_Learning-GPU_팬_소리_담당-7C3AED?style=flat-square" />
<img src="https://img.shields.io/badge/MLOps-모델_어린이집_운영-0EA5E9?style=flat-square" />
<br />
<img src="https://img.shields.io/badge/YOLO-사물을_빤히_봄-00FFFF?style=flat-square&logo=github&logoColor=black" />
<img src="https://img.shields.io/badge/OpenAI-말이_많은_두뇌-412991?style=flat-square&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Tesseract-글자를_끝까지_읽음-4B8BBE?style=flat-square" />
<img src="https://img.shields.io/badge/RAG-문서를_읽은_척이_아님-A78BFA?style=flat-square" />
<img src="https://img.shields.io/badge/AI_Agent-시키면_진짜_함-8B5CF6?style=flat-square" />

<br />

### Infra · Edge · Field

<img src="https://skillicons.dev/icons?i=docker,linux,git,github,arduino,raspberrypi&theme=dark" />

<br />

<img src="https://img.shields.io/badge/PLC-신호는_거짓말하지_않음-22C55E?style=flat-square" />
<img src="https://img.shields.io/badge/AMR_%C2%B7_AGV-바퀴_달린_API-F59E0B?style=flat-square" />
<img src="https://img.shields.io/badge/Serial_%C2%B7_TCP%2FIP-일단_연결부터-0EA5E9?style=flat-square" />
<img src="https://img.shields.io/badge/ESP32-작지만_일을_많이_함-E7352C?style=flat-square&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/On--Premise-우리_서버는_우리가_지킴-64748B?style=flat-square" />

<br />

> Docker는 모두를 격리하고, Git은 제가 무슨 짓을 했는지 기록합니다.

</div>

---

## 🤖 우리 회사에는 사람이 한 명입니다

```mermaid
sequenceDiagram
    autonumber

    actor H as 인간 👨‍💻
    participant A as AI Agent 🤖
    participant B as Spring Backend 🌐
    participant R as Redis ⚡
    participant D as RDBMS 🗄️
    participant K as Kafka 📨
    participant M as ML Model 🧠
    participant C as C# Controller 🏭

    H->>A: "이 업무 매일 반복하는데 자동화 가능?"
    Note over A: 가능 여부 검토 중...<br/>사실 이미 작업 목록 생성 중...
    A-->>H: "가능합니다. 14단계로 나누겠습니다."
    H->>A: "14단계까지 필요해?"
    A-->>H: "문서 포함 27단계입니다."

    A->>B: Workflow 실행 요청
    B->>R: 이거 전에 해본 적 있나?
    R-->>B: Cache Miss (TTL 만료, 쿨하게 잊음)
    B->>D: 설정 및 이력 조회
    D-->>B: 과거 데이터 + 묻어둔 기술부채
    B->>K: produce("work.requested")

    par AI 업무
        K->>M: 추론 요청 consume
        M-->>K: 3번 위치 불량 확률 92.4% (근거: 픽셀을 많이 봄)
    and FA 업무
        K->>C: 설비 작업 consume
        C->>C: PLC Handshake 🤝
        C-->>K: 완료 신호
    end

    K-->>B: 결과 이벤트 수신
    B->>D: COMMIT (ACID하게)
    B->>R: 결과 캐싱 (다음엔 기억하겠다고 함)
    B-->>A: 전체 Workflow 완료
    A-->>H: "완료했습니다. 예외 1건만 확인해 주세요."

    H->>H: 예외 한 건 확인 후 퇴근 준비 ☕
    Note over K,C: 인간은 퇴근하지만<br/>Consumer와 PLC는 2교대 시작 🔥
```

---

## 🧩 다이어그램 더 보기

<details>
<summary><b>🧠 Me as a System</b> — 사람 한 명이 벌인 일의 전체 구조</summary>
<br />

```mermaid
flowchart TB
    H["👨‍💻 Human<br/>아이디어 · 판단 · 커피"]
    A["🤖 AI Agent<br/>분해 · 생성 · 리뷰 · 일 키우기"]
    J["🌐 Spring Boot<br/>API · Workflow · 중간관리"]
    R["⚡ Redis<br/>빠르지만 TTL 지나면 잊음"]
    DB["🗄️ RDBMS<br/>MariaDB · PostgreSQL · SQLite"]
    K["📨 Kafka<br/>일단 다 받아 적음"]
    ML["🧠 Python ML · DL<br/>scikit-learn · YOLO · OCR · LLM"]
    OPS["🚚 MLOps<br/>학습 · 배포 · 감시 · 재학습"]
    VDB["🧭 Vector DB<br/>RAG용 기억 창고"]
    CS["🏭 C# FA Controller<br/>PLC · Serial · TCP/IP"]
    EDGE["📟 ESP32 · Edge<br/>Sensor · LCD · Controller"]
    DEV["⚙️ Physical World<br/>PLC · AMR · AGV · 검사기"]
    DOCKER["🐳 Docker<br/>아무도 도망가지 못하게 격리"]

    H -->|"일을 벌임"| A
    A -->|"일을 더 키움"| J
    J <-->|"캐시"| R
    J --> DB
    J -->|"produce"| K
    K -->|"consume"| ML
    K -->|"consume"| CS
    ML -->|"추론 결과"| K
    ML --> VDB
    OPS -.->|"배포 · 감시"| ML
    CS --> EDGE
    EDGE --> DEV
    DEV -->|"상태 · 결과 · 가끔 알 수 없는 값"| EDGE
    EDGE --> CS
    CS -->|"설비 이벤트"| K
    DOCKER -.-> J
    DOCKER -.-> K
    DOCKER -.-> ML
    J -->|"결과 보고"| H

    style H fill:#020617,stroke:#38BDF8,stroke-width:2px,color:#FFFFFF
    style A fill:#581C87,stroke:#A855F7,stroke-width:2px,color:#FFFFFF
    style J fill:#172554,stroke:#3B82F6,stroke-width:2px,color:#FFFFFF
    style R fill:#450A0A,stroke:#DC382D,stroke-width:2px,color:#FFFFFF
    style DB fill:#042F2E,stroke:#14B8A6,stroke-width:2px,color:#FFFFFF
    style K fill:#18181B,stroke:#A1A1AA,stroke-width:2px,color:#FFFFFF
    style ML fill:#3B0764,stroke:#C084FC,stroke-width:2px,color:#FFFFFF
    style OPS fill:#082F49,stroke:#0EA5E9,stroke-width:2px,color:#FFFFFF
    style VDB fill:#1E1B4B,stroke:#818CF8,stroke-width:2px,color:#FFFFFF
    style CS fill:#052E16,stroke:#22C55E,stroke-width:2px,color:#FFFFFF
    style EDGE fill:#451A03,stroke:#F59E0B,stroke-width:2px,color:#FFFFFF
    style DEV fill:#450A0A,stroke:#EF4444,stroke-width:2px,color:#FFFFFF
    style DOCKER fill:#082F49,stroke:#0EA5E9,stroke-width:2px,color:#FFFFFF
```

</details>

<details>
<summary><b>🔁 MLOps 루프</b> — a.k.a. 모델 육아일기</summary>
<br />

```mermaid
flowchart LR
    A["📥 데이터 수집<br/>Kafka가 다 받아둠"]
    B["🧹 전처리<br/>사실상 본업"]
    C["🏋️ 학습<br/>GPU 일하는 중"]
    D{"📊 평가<br/>운영 데이터에서도?"}
    E["🚀 배포<br/>Docker에 담아 출고"]
    F["👀 모니터링<br/>지표 · 지연 · 드리프트"]
    G["🔁 재학습<br/>세상이 또 바뀜"]

    A --> B --> C --> D
    D -->|"No"| B
    D -->|"Yes"| E --> F
    F -->|"Data Drift 감지"| G
    G --> D

    style A fill:#020617,stroke:#F59E0B,stroke-width:2px,color:#FFFFFF
    style B fill:#020617,stroke:#EF4444,stroke-width:2px,color:#FFFFFF
    style C fill:#172554,stroke:#60A5FA,stroke-width:2px,color:#FFFFFF
    style D fill:#3B0764,stroke:#A855F7,stroke-width:2px,color:#FFFFFF
    style E fill:#052E16,stroke:#22C55E,stroke-width:2px,color:#FFFFFF
    style F fill:#042F2E,stroke:#14B8A6,stroke-width:2px,color:#FFFFFF
    style G fill:#451A03,stroke:#F59E0B,stroke-width:2px,color:#FFFFFF
```

> 코드는 그대로인데 세상이 바뀌는 것. 그것이 Data Drift입니다.

</details>

<details>
<summary><b>🐞 버그 대응 프로세스</b> — 탈출구 없음 주의</summary>
<br />

```mermaid
flowchart TD
    A["버그 발견"] --> B{"재현되는가?"}

    B -->|"Yes"| C["로그 추가"]
    B -->|"No"| D["로그 더 추가"]

    C --> E{"원인 발견?"}
    D --> E

    E -->|"Yes"| F["수정"]
    E -->|"No"| G["패킷 · 타이밍 · Consumer Lag · 캐시 의심"]

    G --> G2["Redis FLUSHALL 충동 억제"]
    G2 --> H["로그에 번호 부여"]
    H --> I["다시 재현"]
    I --> E

    F --> J{"정상 동작?"}
    J -->|"Yes"| K["테스트"]
    J -->|"No"| C

    K --> L{"다시는 안 생길까?"}
    L -->|"아마도"| M["문서화"]
    L -->|"모르겠음"| N["방어 코드 + 알람 추가"]

    N --> M
    M --> O["커밋"]
    O --> P["금요일 오후, 새 버그 등장"]

    P -.-> A

    style A fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF
    style G2 fill:#450A0A,stroke:#DC382D,color:#FFFFFF
    style F fill:#14532D,stroke:#22C55E,color:#FFFFFF
    style M fill:#172554,stroke:#3B82F6,color:#FFFFFF
    style P fill:#713F12,stroke:#F59E0B,color:#FFFFFF
```

> 버그는 제거되는 것이 아닙니다.
> **새로운 버그가 들어올 자리를 비워주는 것입니다.**

</details>

---

## 📟 System Status

```yaml
developer:
  name: WhiteSnake-MrBBoo
  class: AutomationTroublemaker
  version: 2.0.0   # Kafka · Redis · ML · MLOps 패치 적용

  skills:
    fa:      [C#, WinForms, PLC, AMR/AGV, Serial, TCP/IP]
    backend: [Java, Spring Boot, REST API, Docker]
    data:    [MariaDB, MySQL, PostgreSQL, SQLite, Redis, Kafka]
    ml:      [Python, scikit-learn, Deep Learning, YOLO, OpenCV, OCR]
    mlops:   [Training Pipeline, Model Serving, Monitoring, Retraining]
    ai:      [LLM, RAG, Vector DB, AI Agent, Tool Calling]

  runtime:
    coffee: required
    logging: always
    documentation: surprisingly_yes
    automation_instinct: over_enabled
    cache_invalidation: still_hard   # 컴퓨터 과학 2대 난제 중 하나

  status:
    human: "퇴근 각도 계산 중"
    server: "정상 야근 중"
    plc: "신호 대기 중"
    kafka_consumer: "lag 0 (본인 주장)"
    redis: "캐시 히트율로 자존감 유지 중"
    model: "드리프트 감시 중"
    ai_agent: "요청하지 않은 개선점까지 찾는 중"
    bug: "내 PC에서는 재현 안 됨"
```

---

## 🚧 Current Projects

### 🏗️ Smart Control Center

`C# + Spring Boot + Python + Database + Docker`를 역할별로 분리해
설비 제어, 데이터 수집, AI 분석, 운영 모니터링을 하나로 연결하는
**On-Premise Smart Control Platform**을 개발하고 있습니다.

```text
C#          : 장비를 움직임
Spring Boot : 전체 Flow를 관리함
Python      : AI 분석을 담당함
Database    : 모든 것을 기억함
Docker      : 모두를 각자의 방에 넣음
나          : 왜 안 되는지 로그를 봄
```

### 🤖 AI Agent Development

AI Agent를 검색창이 아니라 실제 개발 Workflow에 참여하는 **동료**로 활용하고 있습니다.

* 프로젝트 문맥 분석 · 요구사항 및 작업 분해
* 코드 생성 · 리팩터링 · 리뷰 · 테스트 지원
* 문서와 Decision Log 작성
* 반복적인 유지보수 자동화

> [!NOTE]
> AI Agent를 신뢰합니다. 다만 Merge 버튼은 제가 누릅니다.

### 🧠 Physical AI & Edge

ESP32, 센서, LCD, 설비 제어 장치를 Vision AI와 로컬 AI 서비스에 연결하는 구조를 연구하고 있습니다.

<table>
<tr>
<td width="50%" valign="top">

**📋 기대**

```text
현실 세계에서 이벤트 발생
        ↓
센서와 장비가 감지
        ↓
AI가 판단
        ↓
시스템이 실행
        ↓
사람은 결과만 확인
```

</td>
<td width="50%" valign="top">

**🔥 현실**

```text
현실 세계에서 이벤트 발생
        ↓
통신 끊김 → 재연결
        ↓
상태값 이상
        ↓
로그 추가 → 다시 실행
        ↓
정상 동작
        ↓
왜 정상인지 다시 확인
```

</td>
</tr>
</table>

---

## 📚 Featured Repositories

<table>
<tr>
<td width="50%" valign="top">

### 🧩 [Information Portfolio](https://github.com/WhiteSnake-MrBBoo/information_portfolio)

**Portfolio · Architecture · Case Studies**

Backend, AI Vision, RPA와 자동화 프로젝트의
설계 과정과 기술 사례를 정리한 포트폴리오입니다.

<br/>

<a href="https://github.com/WhiteSnake-MrBBoo/information_portfolio">
  <img src="https://img.shields.io/badge/Explore_Portfolio-181717?style=for-the-badge&logo=github&logoColor=white" alt="Explore Information Portfolio" />
</a>

</td>
<td width="50%" valign="top">

### 🤖 [BBoo Technology](https://github.com/WhiteSnake-MrBBoo/bboo_technology)

**AI · Backend · Workflow Automation**

Spring Boot, AI, QR, LLM을 결합한
서비스 및 업무 자동화 프로젝트입니다.

<br/>

<a href="https://github.com/WhiteSnake-MrBBoo/bboo_technology">
  <img src="https://img.shields.io/badge/Explore_AI_Project-412991?style=for-the-badge&logo=github&logoColor=white" alt="Explore BBoo Technology" />
</a>

</td>
</tr>
</table>

<div align="center">

> **Different projects, same mission:**
> Let humans make decisions. Let systems handle repetition.

</div>

---

## 🐍 WhiteSnake는 오늘도 잔디를 먹습니다

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/output/whitesnake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/output/whitesnake.svg" />
  <img alt="잔디 먹는 흰 뱀" src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/output/whitesnake.svg" />
</picture>

> 잔디를 심는 건 저, 먹는 건 뱀. 생태계는 그렇게 유지됩니다.<br />
> <sub>※ 라이트 모드에서는 흰 뱀이 보호색이 되어 회색 정장을 입고 출근합니다.</sub>

</div>

---

## 🤝 이런 이야기를 좋아합니다

* PLC와 Backend를 어떻게 연결할까? (요즘의 답: 가운데에 Kafka를 둔다)
* AMR · AGV의 상태를 어떻게 안정적으로 관리할까?
* Vision · OCR을 검사 공정에 어떻게 적용할까?
* 이 문제, 정말 딥러닝까지 필요할까? scikit-learn이면 충분하지 않을까?
* Jupyter에서 태어난 모델을 어떻게 공장에서도 살아남게 할까?
* 캐시는 언제 무효화해야 할까? (아무도 자신 있게 대답하지 못함)
* LLM과 RAG를 On-Premise에서 어떻게 운영할까?
* AI Agent에게 어디까지 맡겨야 안전할까?
* 왜 이 버그는 금요일 오후에만 나타날까?

마지막 질문에 대한 답은 아직 연구 중입니다. Kafka 로그를 처음부터 다시 읽어 봐도 없었습니다.

---

## 📬 Contact

<div align="center">

### 자동화할 일이 있다면 이야기해 주세요.

처음에는 작은 프로그램으로 시작할 수 있습니다.

그리고 정신을 차려보면
Backend, Kafka, Redis, ML 모델, MLOps 파이프라인, AI Agent가 포함된
통합 플랫폼이 되어 있을 수도 있습니다.

<br />

<a href="https://github.com/WhiteSnake-MrBBoo">
  <img src="https://img.shields.io/badge/GitHub-WhiteSnake--MrBBoo-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

<a href="mailto:mrbulsapabb@gmail.com">
  <img src="https://img.shields.io/badge/Email-mrbulsapabb%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>

<br />
<br />

> **장비가 말을 안 들으면 프로토콜을 확인하고,**<br />
> **서버가 말을 안 들으면 로그를 확인하고,**<br />
> **모델이 말을 안 들으면 데이터를 확인하고,**<br />
> **사람이 같은 말을 반복하면 자동화를 시작합니다.**

</div>

```text
Human      ● 퇴근 준비 중
Server     ● 야근 준비 완료
Kafka      ● Consumer 2교대 근무 중
Model      ● 재학습 대기 중
AI Agent   ● 시키지도 않은 리팩터링 제안 중
```

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,45:172554,100:1B56FD&height=125&section=footer" alt="footer" />

</div>
