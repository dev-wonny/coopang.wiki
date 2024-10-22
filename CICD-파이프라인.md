**MSA로 프로젝트를 진행 하면 장점이 무엇인가 하면 제일 먼저 떠오르는 부분이 독립적 배포이다.**

### 1️⃣ CICD 툴 결정하기

- CICD 파이프라인에 사용되는 기술들은 여러가지 가 있다. Jenkins, Github Lab, Github Action..
- 우리는 코드의 품질을 높이기 위해 많은 시간을 투자하였고 이에 따라 파이프라인 구축하는데 시간이 부족하였다.
- 다른 기술 툴들을 비교하기 보단 제일 많이 사용해본 Github Action으로 CICD 파이프라인을 구축하기로 결정 하였다.

### 2️⃣ 멀티 모듈에서 MSA의 장점을 살려 CICD파이프라인을 구축..??

- 트러블 슈팅쪽에서도 다루겠지만 멀티 모듈에서 배포를 진행할 시 제일 고려되는 사항은 공통 모듈의 의존을 어떻게 적용을 시키냐 인거 같다. 나 또한 많은 고민을 하였고 결과는 루트 프로젝트에서 해당 서버의 위치로 빌드를 해주면 된다 였다.

### 3️⃣ 모노 레포에서 독립적 배포..??

- 보통 모놀리틱 서비스에서 CICD를 구축하라고 하면 commit이 되면 자동적으로 실행 되게끔 하면 되었다.
- 이번 프로젝트는 MSA로 개발을 진행했고 한번의 commit으로 수정이 일어나지 않은 서버에 대한 재배포가 이루어지면 MSA장점을 죽이는것이나 마찬가지이고 MSA로 진행한게 의미가 사라지게 된다.
- 그래서 도입한게 다음과 같다.
1. 처음에 on.push를 지정해줄때 paths 설정을 해주어 파일 변동을 감지 한다.
```
name: Deploy to EC2

on:
  push:
    branches:
      - #DEV-cicd # 배포할 브랜치 설정.
    paths:
      - ./BOOT/gateway/**
      - ./BOOT/user/**
      - ./BOOT/hub/**
      - ./BOOT/delivery/**
      - ./BOOT/order/**
      - ./BOOT/product/**
      - ./CLOUD/eureka/**
      - ./BOOT/ainoti/**
jobs:
  build:
    runs-on: ubuntu-latest
```


2. application.yml 수정 및 도커 허브에 이미지 빌드 할때 if문을 추가해서 변동이 있는 부분만 적용하도록 하였다.

```
if [[ "${{ github.event.head_commit.message }}" == *"$service"* ]]; then
  echo "${services[$service]}" > "./BOOT/$service/src/main/resources/application.yml"
fi
```

## Github Link
- https://github.com/dev-wonny/coopang/issues/165
- https://github.com/jiminchur/coopang/blob/DEV-cicd/.github/workflows/cicd.yml
