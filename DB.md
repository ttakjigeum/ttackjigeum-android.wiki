# 💾 Database Structure

이 프로젝트는 로컬 데이터와 원격 데이터를 모두 사용하는 **하이브리드 구조**를 채택하고 있습니다.
공통 데이터는 서버에서 관리하고, 개인화된 설정은 로컬 장치에만 저장하여 효율성과 프라이버시를 모두 확보합니다.

## 1. Local Database (Room)
사용자 개인화 설정 및 로컬 상태를 저장하기 위해 **SQLite** 기반의 **Room Database**를 사용합니다.

### Table: `user_configs`
사용자가 설정한 상품별 목표 가격 및 알림 여부를 저장합니다.

| Column Name | Type | Key | Description |
| :--- | :--- | :--- | :--- |
| **product_id** | `LONG` | **PK** | 상품 고유 ID (Firestore Product ID와 매핑됨) |
| **target_price** | `INT` | | 사용자가 설정한 목표 가격 |
| **notification_enabled** | `BOOLEAN` | | 알림 수신 여부 (`true`/`false`) |

---

## 2. Remote Database (Firestore)
모든 사용자가 공유하는 상품 정보와 가격 변동 이력을 저장하기 위해 **NoSQL** 기반의 **Firebase Firestore**를 사용합니다.

### Collection: `products`
등록된 모든 상품 정보를 저장하는 최상위 컬렉션입니다.

| Field Name | Type | Description |
| :--- | :--- | :--- |
| **id** | `Number` | 상품 고유 ID (Auto Increment 또는 Unique Key) |
| **name** | `String` | 상품명 |
| **original_price** | `Number` | 정가 |
| **current_price** | `Number` | 현재 판매가 |
| **url** | `String` | 쇼핑몰 상품 페이지 URL |
| **image_url** | `String` | 상품 이미지 URL |

### Sub-collection: `price_history`
각 `products` 문서 하위에 존재하는 서브 컬렉션으로, 해당 상품의 가격 변동 내역을 저장합니다.
* **Path:** `products/{id}/price_history/{auto-id}`

| Field Name | Type | Description |
| :--- | :--- | :--- |
| **datetime** | `String` | 가격 기록 시간 (ISO 8601 형식 권장) |
| **price** | `Number` | 해당 시점의 가격 |

---

## 🔗 Data Sync Strategy

앱 실행 시 로컬 설정과 원격 데이터를 병합(Merge)하여 사용자에게 보여주는 전략을 취합니다.

```mermaid
graph LR
    Remote[("🔥 Firestore\n(Shared Data)")]
    Local[("💾 Room DB\n(User Config)")]
    Repo[Repository]
    UI[App UI]

    Remote -->|Product Info| Repo
    Local -->|Target Price / Alarm| Repo
    Repo -->|Merge Data| UI
    UI -.->|Update Config| Local
```

1.  **App Launch / Resume**
    * **Firestore**에서 최신 상품 정보(`current_price` 등)를 가져옵니다.
2.  **Local Overlay (Merge)**
    * 가져온 상품 정보에 **Room**에 저장된 `user_configs` 정보(목표 가격, 알림 설정)를 덧씌워 UI에 표시합니다.
3.  **Action (Update)**
    * 사용자가 목표 가격을 변경하거나 알림을 끄면 **Room DB만 업데이트**됩니다.
    * 서버의 공통 데이터(`current_price` 등)에는 영향을 주지 않습니다.