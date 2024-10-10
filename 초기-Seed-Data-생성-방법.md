# 초기 Seed Data 생성 방법

- 각 애플리케이션에서 초기 Seed Data를 생성하려면, `application.yml`에 다음과 같은 설정을 추가하고 `enabled` 값을 `true`로 설정해야 합니다. 
- 이를 통해 초기화 작업이 실행되어 Seed Data가 생성됩니다.

## 1. `application.yml` 설정

각 애플리케이션의 `application.yml` 파일에 아래와 같이 설정을 추가합니다:

```yaml
data:
    init:
        enabled: true  # 초기화 작업을 실행하려면 true, 비활성화하려면 false로 설정
```
- 위 설정에서 data.init.enabled 값이 true로 설정된 경우, 초기화 작업이 실행되며, 해당 애플리케이션의 Seed Data가 생성됩니다. 
- 배포 이후에 Seed Data 초기화를 비활성화하려면 enabled 값을 false로 변경하면 됩니다.


## 2. 초기화 클래스 설명
- 각 애플리케이션의 초기화 클래스들은 다음과 같은 역할을 담당하며, 설정에 따라 데이터가 초기화됩니다.

### 2.1. UserDataInitializer
- 설명: 사용자 관련 데이터를 초기화하는 클래스입니다. 사용자를 생성하고 역할을 부여하는 작업을 담당합니다.
- 주요 역할: Master 사용자, Hub Manager 사용자, Customer 사용자, Shipper 사용자 생성.

### 2.2. ShipperDataInitializer
- 설명: 배송 관련 사용자(Shipper)를 초기화하는 클래스입니다. 허브와 고객을 대상으로 배송을 담당하는 Shipper 사용자를 생성합니다.
- 주요 역할: Shipper Hub, Shipper Customer 생성.

### 2.3. HubDataInitializer
- 설명: 허브 관련 데이터를 초기화하는 클래스입니다. 허브 정보를 등록하고 초기 설정 작업을 진행합니다.
- 주요 역할: 허브 정보 생성 및 관리.

### 2.4. CompanyDataInitializer
- 설명: 회사 관련 데이터를 초기화하는 클래스입니다. 각 허브별로 과일 가게와 핸드폰 가게를 생성합니다.
- 주요 역할: 각 허브별로 회사(과일가게, 핸드폰 가게) 생성.


## 3. 고정된 ID로 테스트 환경 구성
- 초기 Seed Data를 생성할 때, user_id, hub_id, company_id, shipper_id는 고정된 값으로 생성됩니다. 
- 이를 통해 일관된 테스트 환경을 제공하며, 쉽게 테스트할 수 있는 환경을 구축합니다.

## 4. 생성된 데이터 조건
- User: Master 사용자는 4명, HubManager, Shipper_hub는 각 허브 수만큼 1명씩 생성됩니다. Company, Shipper_customer는 각 허브에 2명씩 생성합니다.
- Hub: 총 12개의 허브가 생성되며, 각 허브에 HubManager와 회사(과일가게, 핸드폰 가게)가 연계됩니다.
- Company: 각 허브 마다 2개의 회사(과일가게, 핸드폰 가게)가 생성됩니다.
- Shipper: 각 허브 마다 Shipper Hub 1명과 Shipper Customer 2명, 즉 허브 별로 총 3명의 Shipper 각각 생성됩니다.