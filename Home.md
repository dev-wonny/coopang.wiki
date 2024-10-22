# COOPANG : 물류 관리 및 배송 시스템을 풀필먼트 서비스
![image](https://github.com/user-attachments/assets/69ef6323-fbb3-4f8b-8c11-0d2456784894)

## 🚚 COOPANG 서비스 소개

> **본 시스템은 MSA(Microservices Architecture)와 스프링 부트(Spring Boot)를 기반으로 하며, 쿠팡의 풀필먼트 서비스에서 영감을 받아 설계되었습니다.**

> **상품의 입고부터 출고, 배송에 이르는 전체 물류 프로세스를 효율적으로 관리할 수 있도록 구성되었습니다.** 

> **시스템은 허브스포크(Hub-and-Spoke) 방식으로 설계되어, 물품이 물류 허브에서 고객 근처의 허브로 이동한 후 최종적으로 고객에게 전달됩니다.**



### 풀필먼트 서비스란?
> **풀필먼트 서비스는 주문 처리, 재고 관리, 포장 및 배송을 포함한 전반적인 물류 과정을 외부 업체에 위탁하여 효율적으로 운영하는 서비스입니다**

### 허브스포크 방식이란?
> **허브스포크 방식은 중앙 허브에서 물류를 관리하고, 여러 개의 지점(스포크)으로 상품을 분배하여 고객에게 배송하는 구조입니다.**

---
## 🗓️ 개발 기간
* 2024.09.24 ~ 2024.10.25
* [일정 링크](https://github.com/dev-wonny/coopang/wiki/%EC%9D%BC%EC%A0%95)
* [Github Projects Todo 링크](https://github.com/users/dev-wonny/projects/1)

## 📕 요구사항 명세서
* Wiki에 따로 요구사항 명세서를 기록하였습니다.
* [📘 Wiki - 요구사항 명세서 링크](https://antique-ease-afd.notion.site/7f70de7531674898b18a204d5bc824c6?pvs=4)

## 🛠️ 서버 설계
* 아래 Notion 링크를 통해서 확인 가능합니다.
* [Coopang - 서버 설계 - Notion](https://antique-ease-afd.notion.site/new-f31ecef9e274413280e64301be407833)

## 📙 API 명세서
* API 명세서에 설계에 따라 개발을 하였고, 첫 설계와 다른점이 있다고 생각하면 [🛠️ [API 명세서] 수정 사항 #8](https://github.com/dev-wonny/coopang/issues/8)에 기록하였습니다.
* 아래 Notion 링크를 통해서 확인 가능합니다.
* [Coopang - API 명세서 - Notion](https://antique-ease-afd.notion.site/9897539e2e254f6b8d5ce2528ec2e373?pvs=4)

## 📄 테이블 설계서
* 요구사항 명세서의 **데이터 베이스 설계**의 규칙에 따라 작성하였습니다.
* 아래 Notion 링크를 통해서 확인 가능합니다.
* [Coopang - 테이블 설계서 - Notion](https://antique-ease-afd.notion.site/down-grade-a8766e06208e4857b113aa6cfb114422?pvs=4)

## 📋 ERD
* 테이블 설계서에 따라 만든 ERD입니다.
![image](https://github.com/user-attachments/assets/21f0aecc-7058-4239-8e4c-addc30a2ca60)


## 📀 Git Branch 및 Git Commit 전략

* Git Commit 전략
    * 자세한 내용은 [📦 6. Git Branch 및 Git Commit 전략](https://github.com/dev-wonny/coopang/wiki/%F0%9F%93%A6-6.-Git-Branch-%EB%B0%8F-Git-Commit-%EC%A0%84%EB%9E%B5) 에서 확인 가능합니다.

## 🎥 시연 영상
* [ ▶ 시연영상 YouTube 링크]()

---
## 주요 시나리오

<aside>

1️⃣ 상품에 대한 결제 진행

</aside>

<aside>

2️⃣ 주문 등록하기

</aside>

<aside>

3️⃣ 주문 결과 조회하기

</aside>

<aside>

4️⃣ 배송 등록하기

</aside>

<aside>

5️⃣ 허브 간 이동

</aside>

<aside>

6️⃣ 고객에게 배송

</aside>

---

## 🎯 프로젝트 목표

- **대규모 트래픽**
    **JMeter를 활용해 100개의 쓰레드로 테스트를 진행할 예정, 목표는 처리량이 200.0/sec 이상이고, 지연 시간을 최소화하며 오류율은 0.00%로 유지하는 것**
    
- **동시성 제어**
    **여러 사용자가 동시에 시스템을 이용할 때 데이터의 일관성을 유지하기 위해 동시성 제어를 도입할 계획**
    
- **스케줄링을 통한 배송 관리**
    **효율적인 스케줄링을 통해 배송 관리를 좀 더 체계적으로 운영할 예정**
    
- **배포 및 운영**
    **MSA의 장점을 살려 독립적으로 수정된 부분이 자동으로 배포되도록 설정**
    
- 멀티모듈
    **멀티 모듈을 적용하여 독립적인 모듈을 사용하도록 설정**
---

## 🛠️ 인프라 설계도

![image](https://github.com/user-attachments/assets/3fd1566a-e87b-440a-af99-284e0c0e5bfc)
