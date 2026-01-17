## 🏗 Architecture

이 프로젝트는 **Clean Architecture** 원칙을 따르며, **관심사의 분리(Separation of Concerns)**를 위해 세 가지 주요 계층(Presentation, Domain, Data)으로 구성되어 있습니다.
각 계층은 명확한 역할과 책임을 가지며, 의존성 규칙에 따라 단방향으로 흐릅니다.

### 🔄 Dependency Flow (의존성 흐름)

> **핵심 규칙:**
> * **Presentation** ➡ **Domain** ⬅ **Data**
> * **Domain** 계층은 가장 안쪽에 위치하며, 다른 어떤 계층(Presentation, Data)도 알지 못하는 **독립적인 계층**입니다.

```mermaid
graph TD
    subgraph Presentation ["Presentation Layer"]
        UI["View (Compose)"] --> VM[ViewModel]
    end

    subgraph Domain ["Domain Layer"]
        VM --> UC[UseCase]
        UC --> RepoInterface["Repository Interface"]
        Model[Model]
    end

    subgraph Data ["Data Layer"]
        RepoImpl["Repository Impl"] -.->|.implements.| RepoInterface
        RepoImpl --> DS[DataSource]
    end

    classDef domain fill:#f9f,stroke:#333,stroke-width:2px;
    class Domain domain;