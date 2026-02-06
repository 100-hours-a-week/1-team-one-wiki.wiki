# ☁️ Cloud Wiki – 클라우드 인프라 위키

## 목적
초기에는 단일 서버로 시작하지만, 점진적으로 사용자 증가에 대비해 안정적이고 확장 가능한 클라우드 인프라로 확장할 계획입니다. 이를 위해 수작업 배포부터 CI/CD, IaC, 컨테이너 오케스트레이션, 모니터링까지 6단계로 나눈 설계 프로세스를 통해서 점진적 전환을 진행합니다.

## 프로젝트 방향성
- **초기**: 단일 인스턴스에 모든 구성 수동 배포
- **중기**: 다중 인스턴스로 분리 및 GitHub Actions 중심의 자동화 구축
- **후기**: AWS EKS를 활용한 마이크로서비스로 전환
- **최종 목표**: 풀 오토메이션 인프라, 고가용성 아키텍처, 실시간 모니터링 환경

---

## 설계 문서
### [[1단계: 빅뱅 방식 수작업 배포 설계| [cloud]-빅뱅-방식-수작업-배포-설계]]
초기 서버 수작업 배포 방식 설계 및 리스크 도출

### [[2단계: CI 파이프라인 설계| [cloud]-CI-파이프라인-설계]]
자동 빌드 및 테스트를 위한 통합 프로세스 설계

### [[3단계: CD 파이프라인 설계| [cloud]-CD-파이프라인-설계]]
운영 환경 자동 배포 및 롤백 전략 수립

### [[4단계: Docker 컨테이너화 배포 | [cloud]-Docker-컨테이너화-배포]]
서비스 확장에 따라 컨테이너를 적용한 아키텍처 설계

### [[5단계: kubeadm 오케스트레이션 도입 | [cloud]-kubeadm-오케스트레이션-도입]]
kubeadm 기반 쿠버네티스 클러스터를 구성하고, 배포·확장·복구를 오케스트레이션 수준으로 관리

---

## 배포 문서: v1
### [[Terraform 도입 | [cloud]-terraform-도입]]   
GCP 기반 인프라 IaC 변환 (Terraform) 

### [[수동 롤백 프로세스와 장애 알림 시스템 | [cloud]-롤백-장애알림]]
수동 롤백 프로세스 정립 및 장애 알림 시스템 구축   

### [[알림 서비스 SLI/SLO 및 배포 검증 기준 | [cloud]-SLI-SLO-배포검증]]
알림 서비스의 신뢰성 지표와 Error Budget 기반 배포 제어 정책 (MVP v1 기준)

---

## 배포 문서: v2

---

## 배포 문서: v3

---

## 이슈 리포트

| 날짜 | 제목 | 유형 | 링크 |
|------|------|------|------|
| 2025-01-29 | Nginx Worker 커넥션 고갈 장애 | 장애 | [📄Report](https://github.com/100-hours-a-week/1-team-one-cloud/blob/dev/.github/ISSUE_REPORTS/26-01-29-ISSUE_REPORT.md) |
| 2025-02-03 | 병목 구간 파악을 위한 부하 테스트 | 장애 | [📄Report](https://github.com/100-hours-a-week/1-team-one-cloud/blob/dev/.github/ISSUE_REPORTS/26-02-03-ISSUE_REPORT.md) |
| 2025-02-05 | DDoS 공격으로 인한 서비스 장애 및 대응 보고서 | 장애 | [📄Report](https://github.com/100-hours-a-week/1-team-one-cloud/blob/dev/.github/ISSUE_REPORTS/26-02-05-ISSUE-REPORT.md) |

> 💡 **이슈 리포트 작성 가이드**
> - 장애/이슈 발생 시 `.github/ISSUE_REPORTS/` 경로에 `YY-MM-DD-ISSUE_REPORT.md` 형식으로 작성
> - 작성 후 위 표에 날짜, 제목, 유형, 링크 추가