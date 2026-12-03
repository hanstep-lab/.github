# 신한걸음 (Shinhan Step)

> 금융의 첫걸음부터 성장의 다음 걸음까지
> 국내 거주 외국인을 위한 AI 금융 성장 지원 플랫폼

신한커리어넥스트 2회차 최종 팀 프로젝트 · 2026.10.19 ~ 2026.11.27

---

## 해결하려는 문제

국내 체류 외국인 278만 명 가운데 216만 명(77.6%)은 90일 넘게 머무는 장기체류자입니다. 매달 급여를 받고, 본국에 송금하고, 저축하는 고객입니다. (법무부 출입국·외국인정책본부 체류외국인 통계, 2025년 말 기준)

그런데 이용할 수 있는 금융은 체류자격, 남은 체류 기간, 근무 기간에 따라 사람마다 다릅니다. 이 조건을 알려 줄 창구는 가깝지 않아서, 금융 정보를 은행에서 얻는 외국인은 10명 중 1명이 안 됩니다. (IBK경제연구소 「2026 개인금융 인사이트」 외국인 200명 면접조사, 2025.10)

신한걸음은 사용자의 실제 금융 흐름과 체류 정보를 바탕으로, **지금 나에게 맞는 금융**과 **다음 체류 단계를 위해 준비할 것**을 함께 안내합니다.

## 주요 기능

신한 SOL Global 안에서 여는 앱인앱 서비스를 가정했습니다.

<!-- 캡처 이미지는 "캡처" 자리를 <img src="이미지 주소" width="200"> 으로 바꿔 넣습니다. -->

| 온보딩 | AI 금융비서 | 해외송금 | 환율 알림 |
|:---:|:---:|:---:|:---:|
| <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/4d3d7099-2f6c-4a7d-b577-504ce60e47b9" />| <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/b001a69b-ec1b-4c1d-aa04-67f038eab8cc" />| <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/93d1fca5-aff9-48bd-97fb-e9f2408804c3" />| <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/85eae2bf-3d8a-4823-9249-03597bef04fd" />|
| 언어 선택, 외국인등록증 OCR, 마이데이터 연결 동의, 금융 목표·필수 확보액 입력 | 도구 호출로 실제 분석 결과·체류 정보·정책 문서를 조회해 답하는 다국어 챗봇 | 환율 확인부터 송금 견적, 확인 카드, 송금 실행까지 | 통화별 환율 추이와 목표 환율 도달 알림 |

| 금융 분석·상품 추천 | 대안신용 사전진단 | 비자 성장 로드맵 | 정책 검색 |
|:---:|:---:|:---:|:---:|
| <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/c36f6ad0-341d-44fe-b85d-fec9b0d248b8" /> | <img width="1126" height="2292" alt="image" src="https://github.com/user-attachments/assets/722aaf53-6835-4216-a92c-bae02d273222" />| <img width="1126" height="2190" alt="image" src="https://github.com/user-attachments/assets/d62a09ec-f6e9-432d-9e8a-557b9c7647af" />| <img width="1125" height="2184" alt="image" src="https://github.com/user-attachments/assets/1efc6636-0ed8-4b9e-8313-60d150255ad5" />|
| 소득·지출·본국 송금으로 월 여유자금을 계산하고, 남은 체류 기간 안에 만기가 끝나는 예금·적금 추천 | 신용 이력이 부족해도 통신비·송금·체류·건보 납부 같은 생활 데이터로 모의 점수 확인 | E-7-4 점수 사전진단, 신청 가능일, 다음 체류 단계 준비 순서 안내 | 정부 공식 문서 기반 체류 정책 검색, 출처·시행일 표시 |

### 사용 시나리오

한국에서 4년째 일하는 Mark(E-9 비전문취업)의 질문 네 가지로 서비스를 설명합니다.

| 장면 | Mark의 질문 | 신한걸음의 답 |
|---|---|---|
| 1. 송금 | "어머니께 70만 원 보내 줘" | 적용 환율과 현지 수취 예상액을 카드로 보여 주고 송금 화면으로 연결 |
| 2. 저축 | "송금하고 남은 돈은 어떻게 모으면 좋을까요?" | 월 여유자금과 남은 체류 기간에 맞는 적금 추천 |
| 3. 대출 | "신용 이력이 없다는데 대출받을 수 있을까요?" | 대안신용 사전진단으로 모의 점수와 진단 근거 5가지 확인 |
| 4. 정착 | "오래 일하면서 살고 싶어요. 어떤 비자를 준비하면 될까요?" | E-7-4 점수 사전진단과 신청 가능일, 준비 순서 안내 |

## 설계 원칙

- **금액 계산은 코드로**: LLM은 도구가 준 결과로만 답합니다. 금액, 점수, 환율, 금리는 서버 코드가 계산합니다.
- **오래 걸리는 작업은 큐로**: 등록증 OCR과 정책 문서 적재는 RabbitMQ로 나눠 처리합니다.
- **개인정보는 최소 권한으로**: 등록증은 외부로 보내지 않고 자체 서버에서 인식합니다. 큐에는 ID만 싣고, 원본은 사용자가 확정하면 바로 삭제합니다.

## 아키텍처

<img width="3844" height="1714" alt="image" src="https://github.com/user-attachments/assets/47d46cb6-8d47-44b1-8335-4883402d6733" />


운영은 서버 1대에서 Docker Compose로 모든 서비스를 띄웁니다.

## 기술 스택

**Frontend**

![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=flat&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Expo Router](https://img.shields.io/badge/Expo%20Router-000020?style=flat&logo=expo&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat)
![i18next](https://img.shields.io/badge/i18next-26A69A?style=flat&logo=i18next&logoColor=white)

**Backend**

![Java 21](https://img.shields.io/badge/Java%2021-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![Spring Security JWT](https://img.shields.io/badge/Spring%20Security-JWT-6DB33F?style=flat&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=flat&logo=spring&logoColor=white)
![Spring AMQP](https://img.shields.io/badge/Spring%20AMQP-6DB33F?style=flat&logo=spring&logoColor=white)
![springdoc](https://img.shields.io/badge/springdoc-85EA2D?style=flat&logo=swagger&logoColor=black)

**AI · OCR**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Claude Haiku](https://img.shields.io/badge/Claude%20Haiku-D97757?style=flat&logo=anthropic&logoColor=white)
![BGE-M3](https://img.shields.io/badge/BGE--M3-FFD21E?style=flat&logo=huggingface&logoColor=black)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat&logo=paddlepaddle&logoColor=white)

**Data · Infra**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB Vector Search](https://img.shields.io/badge/MongoDB-Vector%20Search-47A248?style=flat&logo=mongodb&logoColor=white)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare%20R2-F38020?style=flat&logo=cloudflare&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat&logo=rabbitmq&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat&logo=caddy&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat)

## 검증

| 항목 | 결과 |
|---|---|
| 자동 테스트 | 세 저장소 합계 2,034개 (AI·OCR 1,185 / Spring 750 / 프론트엔드 99) |
| 금융 정책 답변 | 고정 질문 96개 중 정답 11개 → 66개, 위험 오답 7건 → 0건 |
| 비자 정책 검색 | 24문항 모두 정답 문서가 상위 5개 안에 포함 |
| 답변 언어 | 영어 설정에서 영어로만 답한 회차 10/15 → 15/15 |
| 등록증 OCR | 1건 처리 34.2초 → 2.05초 |
| 메시지 큐 장애 | RabbitMQ를 껐다 켠 뒤에도 그동안 들어온 OCR 요청 10건 모두 전달 |

테스트 수는 2026.11.24 develop 브랜치의 테스트 함수 수 기준입니다.

## 저장소

| 저장소 | 내용 |
|---|---|
| [hanstep-frontend](https://github.com/hanstep-lab/hanstep-frontend) | React Native 앱 |
| [hanstep-backend](https://github.com/hanstep-lab/hanstep-backend) | Spring Boot API, DB 스키마, 로컬 인프라, 운영 배포 |
| [hanstep-AI](https://github.com/hanstep-lab/hanstep-AI) | AI 에이전트, RAG, 계산 엔진, OCR |
| [.github](https://github.com/hanstep-lab/.github) | 공통 이슈·PR 템플릿 |

## 팀

| 이름 | 역할 |
|---|---|
| 이태건 (팀장) | BE/AI, 금융 에이전트, 금융 정책·상품 RAG 설계, 최종 발표 |
| 신재현 | 기획 총괄, 대안신용평가 모델 설계, FE |
| 이지연 | FE 메인, 외국인등록증 OCR 엔진 설계 |
| 오지수 | AI, 비자 로드맵, RabbitMQ, 환율 설계 |

---

대안신용 점수와 E-7-4 점수는 모의 사전진단이며 실제 대출 승인이나 비자 심사 결과가 아닙니다. 이 프로젝트는 교육 과정의 결과물이며 신한은행의 공식 서비스가 아닙니다.
