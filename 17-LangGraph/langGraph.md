# 🦜🕸️ LangGraph 실습 가이드: 핵심 요약 및 로드맵

LangGraph는 LLM을 활용한 **상태 기반(Stateful)**, **다중 행위자(Multi-actor)** 어플리케이션을 구축하기 위한 라이브러리입니다. 기존 LangChain의 Chain(DAG, 비순환 그래프)과 달리, **순환(Cycle)**을 허용하여 에이전트가 스스로 판단하고 루프를 돌 수 있게 만드는 것이 핵심입니다.

---

## 1. 🎯 핵심 요약 (Core Concepts)

LangGraph를 관통하는 3가지 핵심 개념입니다. 실습 시 이 구조를 머릿속에 그리고 시작하세요.

1.  **State (상태)**: 그래프의 "메모리"입니다. 모든 노드(Node)가 이 상태를 공유하고 읽고 씁니다. `TypedDict`나 Pydantic 모델로 정의하며, 데이터가 노드를 거칠 때마다 어떻게 업데이트(덮어쓰기 vs 추가하기)될지 정의하는 것이 가장 중요합니다.
2.  **Nodes (노드)**: 실제 "작업"을 수행하는 함수입니다. (예: LLM 호출, 도구 실행, 문서 검색 등). 현재 State를 입력받아 새로운 State를 반환합니다.
3.  **Edges (엣지)**: 노드와 노드 사이의 "연결"입니다.
    * **Normal Edge**: A 노드 끝나면 무조건 B 노드로 이동.
    * **Conditional Edge (조건부 엣지)**: LLM의 판단 결과에 따라 다음에 실행할 노드를 동적으로 결정 (분기 처리).

---

## 2. 🚀 실습 로드맵 (우선순위별)

파일 트리가 체계적으로 잘 되어 있습니다. 폴더 순서대로 가되, 너무 많으므로 **필수 코스**를 찍어드립니다.

### Phase 1: 기초 다지기 (01-Core-Features)
> LangGraph의 문법과 작동 원리를 이해하는 단계입니다. 무조건 여기서 시작하세요.

1.  **`01-introduction.py` & `01-LangGraph-Introduction.ipynb`**: 그래프 선언, 컴파일, 실행의 기본 흐름 파악.
2.  **`02-LangGraph-ChatBot.ipynb`**: 가장 단순한 형태의 그래프 구조 이해.
3.  **`03-LangGraph-Agent.ipynb`**: **(중요)** LLM이 스스로 도구를 선택하고 실행하는 '에이전트' 패턴의 기초.
4.  **`04-LangGraph-Agent-With-Memory.ipynb`**: **(필수)** `checkpointer`를 사용해 대화 맥락을 유지하는 법. (이거 모르면 실전 앱 못 만듭니다.)
5.  **`06-LangGraph-Human-In-the-Loop.ipynb`**: 사람이 중간에 개입(승인/수정)하는 패턴. 실제 서비스에서 매우 중요합니다.
6.  **`08-LangGraph-State-Customization.ipynb`**: State를 덮어쓰지 않고 `append`(추가)하는 Reducer 개념 익히기.

### Phase 2: RAG 구조화 (02-Structures)
> 배운 기초를 활용해 '똑똑한 검색 시스템(RAG)'을 만드는 패턴입니다.

1.  **`02-LangGraph-Naive-RAG.ipynb`**: LangGraph로 구현하는 기본 RAG.
2.  **`03-LangGraph-Add-Groundedness-Check.ipynb`**: 할루시네이션 잡는 법 (팩트 체크 노드 추가).
3.  **`04-LangGraph-Add-Web-Search.ipynb`**: 검색 결과가 없으면 구글링하도록 분기 처리.
4.  **`06-LangGraph-Agentic-RAG.ipynb`**: **(추천)** 에이전트가 스스로 검색 전략을 짜는 고급 RAG.

### Phase 3: 고급 에이전트 & 논문 구현 (03-Use-Cases)
> 복잡한 로직이나 최신 논문(Paper)에 나온 아키텍처를 구현합니다.

1.  **`03-LangGraph-CRAG.ipynb` (Corrective RAG)**: 검색 결과가 구리면 보정하는 패턴.
2.  **`04-LangGraph-Self-RAG.ipynb`**: 스스로 생성한 답을 평가하고 다시 생성하는 패턴.
3.  **`07-LangGraph-Multi-Agent-Supervisor.ipynb`**: **(고급)** 팀장(Supervisor) 에이전트가 하위 에이전트(Coder, Designer 등)에게 업무를 지시하는 계층형 구조.

---

## 3. 💡 실습 꿀팁 (TIP)

* **시각화 활용하기**: 코드를 짤 때마다 `graph.get_graph().draw_mermaid_png()`를 꼭 실행해서 눈으로 흐름을 확인하세요. 머릿속 로직과 실제 그래프가 다를 때가 많습니다.
* **State 관리가 90%**: 에러의 대부분은 State 정의에서 나옵니다.
    * 값이 덮어씌워지는지(`result = x`), 누적되는지(`result += x`) `Annotated` 타입을 잘 확인하세요.
* **무한 루프 조심**: LangGraph는 순환(Loop)을 허용하므로, 종료 조건(Conditional Edge)을 잘못 짜면 영원히 돕니다. `recursion_limit` 설정을 통해 안전장치를 두세요.
* **LangSmith 필수**: 복잡한 그래프는 `print()`로 디버깅하기 힘듭니다. LangSmith를 연결해두면 각 노드 사이에서 데이터가 어떻게 변하는지 추적(Trace)하기 훨씬 쉽습니다.
* **파일 분리**: `02-Structures` 폴더의 `rag` 폴더처럼, 문서 로더나 유틸리티 함수는 별도 파일(`utils.py`)로 빼는 게 그래프 로직을 깔끔하게 유지하는 비결입니다.
* 