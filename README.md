<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/nameplate-dark.svg">
  <img width="100%" alt="WhiteSnake 명판. 별칭 MrBBoo, Automation Troublemaker. 반복 업무를 보면 자동화부터 시킵니다. 형식 FA × Backend × ML × MLOps, 정격 입력 커피 3잔/일." src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/nameplate-light.svg">
</picture>

PLC와 Backend를 잇는 법, 공장에서도 살아남는 모델, AI Agent에게 어디까지 맡길지 같은 이야기를 좋아합니다.
자동화할 일이 있다면 [메일](mailto:mrbulsapabb@gmail.com)로 이야기해 주세요. 작은 프로그램으로 시작해도, 정신을 차려 보면 Kafka와 MLOps가 붙은 통합 플랫폼이 되어 있을 수 있습니다.

## 작동 원리

제 업무 규칙을 PLC 래더로 옮겼습니다. 파랗게 켜진 접점이 지금 통전 중인 조건입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/ladder-dark.svg">
  <img width="100%" alt="업무 규칙 래더. 반복 업무가 세 번이면 자동화 착수, 설비 이벤트는 Kafka로, 캐시 미스는 DB를 거쳐 Redis에 저장, 드리프트가 감지되면 재학습, 서버는 상시 가동. 예외가 항상 1건 있어서 퇴근 코일은 꺼져 있고, 금요일 오후에는 버그 코일이 켜진다." src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/ladder-light.svg">
</picture>

## 장비 구성

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/rack-dark.svg">
  <img width="100%" alt="기술 스택 랙. 연산: C#, .NET, Java 21, Python, WinForms. 서비스: Spring Boot, Flask, REST API, Docker. 통신: Kafka, Redis, Serial, TCP/IP, Socket, Handshake. 기억: RDBMS, MariaDB, MySQL, PostgreSQL, SQLite, Vector DB. 지능: 머신러닝, 딥러닝, scikit-learn, YOLO, OpenCV, OCR, LLM·RAG. 운영: MLOps, 모델 서빙, 모니터링, AI Agent, Git, Linux. 현장: PLC, AMR·AGV, ESP32, Arduino, Raspberry Pi, 검사기." src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/rack-light.svg">
</picture>

## 가동 중인 라인

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/andon-dark.svg">
  <img width="100%" alt="프로젝트 현황판. 1라인 Smart Control Center 가동, 2라인 AI Agent Workflow 가동, 3라인 Physical AI and Edge 시운전." src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/main/assets/andon-light.svg">
</picture>

## 문서 보관함

- [**information_portfolio**](https://github.com/WhiteSnake-MrBBoo/information_portfolio): Backend, AI Vision, RPA, 자동화 프로젝트의 설계 과정과 기술 사례
- [**bboo_technology**](https://github.com/WhiteSnake-MrBBoo/bboo_technology): Spring Boot, AI, QR, LLM을 묶은 서비스와 업무 자동화

## 정비 매뉴얼

<details>
<summary><b>v2.0 릴리스 노트</b> (랙의 노란 램프가 이번에 들어온 부품입니다)</summary>
<br>

```diff
@@ MrBBoo v2.0.0 (2026.12) @@
+ [Added]       Kafka             PLC 신호도 이제 토픽으로 받습니다
+ [Added]       Redis             자주 묻는 건 외우고, TTL 지나면 쿨하게 잊습니다
+ [Added]       Machine Learning  "일단 딥러닝"보다 "일단 베이스라인"부터 만듭니다
+ [Added]       scikit-learn      fit()은 한 줄, 전처리는 삼백 줄
+ [Added]       Deep Learning     GPU 팬 소리만 듣고 학습 진행률을 압니다 (거짓말)
+ [Added]       MLOps             모델은 배포한 날부터 늙는다는 걸 알게 됐습니다
+ [Upgraded]    RDBMS             쿼리보다 실행 계획(EXPLAIN)을 먼저 봅니다
- [Deprecated]  "간단한 거죠?"에 바로 "네"라고 대답하는 기능
! [Known Issue] 금요일 오후에만 나타나는 버그, 여전히 재현 불가
```

</details>

<details>
<summary><b>사용 설명서</b></summary>
<br>

| 항목 | 상태 |
| --- | --- |
| 주요 동력원 | 커피, 로그, 이상하게 안 되는 코드 |
| 선호 업무 | 반복 업무 제거, 시스템 연결, 장애 원인 추적 |
| 특기 | PLC와 서버 사이에서 통역하기 (v2.0부터 Kafka로 동시통역) |
| 취미 | 로그에 번호 붙이기, 실행 계획 읽기 |
| 습관 | 정상 동작해도 로그 한 줄과 메트릭 하나를 더 넣음 |
| 약점 | "간단한 기능 하나만", "정확도 99%면 되는 거죠?" |
| 천적 | 재현되지 않는 버그, 소리 없이 다가오는 Data Drift |

```text
반복 1회차 │ "이거 한두 번이면 그냥 하지 뭐."
반복 3회차 │ "잠깐만. 이건 내가 할 일이 아니라 서버가 할 일인데?"
반복 5회차 │ automation-project/ 폴더 생성 완료
반복 7회차 │ Kafka 토픽 3개, Redis 키 12개, 학습된 모델 1개가 생김
반복 9회차 │ 이제 아무도 반복하지 않음. 대신 서버가 야근함.
```

AI Agent에게 모든 권한을 주지는 않습니다. 처음엔 문서를, 다음엔 코드를 맡기고, 마지막엔 Git diff를 확인합니다. 바이브 코딩은 Agent가, 코드 리뷰는 정신 차린 제가 합니다.

</details>

<details>
<summary><b>MrBBoo.cs</b></summary>
<br>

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

```text
automation-project/
├── device-controller/   # C#      : 장비랑 대화하는 곳
├── backend/             # Spring  : 중간 관리자 사무실
├── ai-service/          # Python  : 똑똑한 척 담당
├── ml-pipeline/         # MLOps   : 모델 어린이집
├── infra/               # Kafka · Redis · Docker : 배관 공사
└── README_이번에는_진짜_최종_v3.md
```

</details>

<details>
<summary><b>우리 회사에는 사람이 한 명입니다</b> (시퀀스 다이어그램)</summary>
<br>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#14253F','primaryTextColor':'#E8EDF6','primaryBorderColor':'#5B8CFF','lineColor':'#8F9DB5','signalColor':'#8F9DB5','signalTextColor':'#8F9DB5','noteBkgColor':'#F2B200','noteTextColor':'#1A222B','noteBorderColor':'#F2B200','actorLineColor':'#3C5381','fontFamily':'IBM Plex Sans KR, sans-serif'}}}%%
sequenceDiagram
    autonumber

    actor H as 인간
    participant A as AI Agent
    participant B as Spring Backend
    participant R as Redis
    participant D as RDBMS
    participant K as Kafka
    participant M as ML Model
    participant C as C# Controller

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
        C->>C: PLC Handshake
        C-->>K: 완료 신호
    end

    K-->>B: 결과 이벤트 수신
    B->>D: COMMIT (ACID하게)
    B->>R: 결과 캐싱 (다음엔 기억하겠다고 함)
    B-->>A: 전체 Workflow 완료
    A-->>H: "완료했습니다. 예외 1건만 확인해 주세요."

    H->>H: 예외 한 건 확인 후 퇴근 준비
    Note over K,C: 인간은 퇴근하지만<br/>Consumer와 PLC는 2교대 시작
```

</details>

<details>
<summary><b>MLOps 루프</b> (모델 육아일기)</summary>
<br>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#14253F','primaryTextColor':'#E8EDF6','primaryBorderColor':'#5B8CFF','lineColor':'#8F9DB5','fontFamily':'IBM Plex Sans KR, sans-serif'}}}%%
flowchart LR
    A["데이터 수집<br/>Kafka가 다 받아둠"]
    B["전처리<br/>사실상 본업"]
    C["학습<br/>GPU 일하는 중"]
    D{"평가<br/>운영 데이터에서도?"}
    E["배포<br/>Docker에 담아 출고"]
    F["모니터링<br/>지표 · 지연 · 드리프트"]
    G["재학습<br/>세상이 또 바뀜"]

    A --> B --> C --> D
    D -->|"No"| B
    D -->|"Yes"| E --> F
    F -->|"Data Drift 감지"| G
    G --> D

    style G fill:#F2B200,stroke:#F2B200,color:#1A222B
```

```text
Jupyter   : "정확도 98% 나왔습니다!"
운영 서버 : "...그 모델 누구세요?"
MLOps     : 둘을 화해시키는 일
```

</details>

<details>
<summary><b>버그 대응 프로세스</b> (탈출구 없음)</summary>
<br>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#14253F','primaryTextColor':'#E8EDF6','primaryBorderColor':'#5B8CFF','lineColor':'#8F9DB5','fontFamily':'IBM Plex Sans KR, sans-serif'}}}%%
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

    style A fill:#D93B3B,stroke:#D93B3B,color:#FFFFFF
    style P fill:#F2B200,stroke:#F2B200,color:#1A222B
```

버그는 제거되는 것이 아니라, 새로운 버그가 들어올 자리를 비워 주는 것입니다.

</details>

<details>
<summary><b>system-status.yaml</b></summary>
<br>

```yaml
developer:
  name: WhiteSnake-MrBBoo
  class: AutomationTroublemaker
  version: 2.0.0   # Kafka · Redis · ML · MLOps 패치 적용

  runtime:
    coffee: required
    logging: always
    documentation: surprisingly_yes
    automation_instinct: over_enabled
    cache_invalidation: still_hard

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

</details>

## 잔디 먹는 흰 뱀

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/output/whitesnake-dark.svg">
  <img width="100%" alt="기여 그래프를 먹는 흰 뱀 애니메이션" src="https://raw.githubusercontent.com/WhiteSnake-MrBBoo/WhiteSnake-MrBBoo/output/whitesnake.svg">
</picture>

<sub>장비가 말을 안 들으면 프로토콜을, 서버가 말을 안 들으면 로그를, 모델이 말을 안 들으면 데이터를 확인합니다. 사람이 같은 말을 반복하면 자동화를 시작합니다.</sub>
