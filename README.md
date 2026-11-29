# 엔터프라이즈 프라이빗 클라우드와 Private AI 실무 가이드

**전략, 플랫폼, 앱과 에이전트 서비스까지 현장에서 바로 참고할 수 있게 정리한 공개 가이드 세 편입니다.**

다루는 범위는 VCF 기반 Modern Private Cloud, PAIF와 PAIS로 구현하는 Private AI, 그리고 기업의 AI 전환을 뜻하는 Enterprise AI Transformation, 줄여서 AX입니다.

## 가이드 구성

세 가이드는 **전략 → 플랫폼 → 실행** 순서로 구성되어 있습니다. 가이드 사이에 관련 문서 링크를 수록해 필요한 부분만 골라 읽을 수 있습니다. 1번 가이드는 특정 제품이나 실행 환경을 전제하지 않습니다. 문제를 정의하고 검증한 뒤 실행 환경으로 사내 구축을 선택한 경우에 2번과 3번으로 이어집니다.

| 1. 전략 → | 2. 플랫폼 → | 3. 실행 |
|---|---|---|
| **[기업용 AX 방법론](https://github.com/JaeHoYun/enterprise-ax-methodology)**<br>벤더 중립 | **[VCF Private AI 인프라](https://github.com/JaeHoYun/vcf-private-ai)**<br>PAIF / PAIS, Primer 포함 | **[VCF Private AI 앱과 에이전트 서비스](https://github.com/JaeHoYun/vcf-private-ai-apps)** |
| 출발점 → 문제 정의 → 검증 → 해결 경로와 실행 환경 → 조직과 확장 | 인프라 → 데이터 → 서빙 → RAG, 보안, 사이징, 통합 설계 | 기획과 선정 → 설계 → 구축 → 검증과 출시 → 운영과 종료 |
| 무엇이 문제이고, 누가 어디서 해결할 것인가 | 사내에 구축한다면 어떤 인프라로 구현할 것인가 | 그 플랫폼을 기반으로 어떤 서비스를 만들 것인가 |

1. **[기업용 AX 방법론 가이드](https://github.com/JaeHoYun/enterprise-ax-methodology).** 전략 단계를 다룹니다. AX 착수 전 단계의 전체 개요를 벤더 중립으로 안내합니다. 중심은 문제 정의입니다. 조직의 출발점을 네 유형으로 가리고, 일곱 가지 시선으로 문제를 찾고, 왜 지금까지 못 풀었는가와 AI가 아니어도 풀리는가라는 두 관문 질문을 거쳐 문제를 정의한 뒤 작게 검증합니다. 누가 해결할 것인가와 어디서 운영할 것인가는 그다음의 선택지로 같은 무게로 다룹니다. 해결 주체는 내부 개발, 외부 전문가와 FDE, 솔루션 구매, SI 위탁 가운데에서 고르고, 운영 위치는 퍼블릭, 온프렘, 혼합 가운데에서 고릅니다. FDE는 Forward Deployed Engineer의 약자로, 공급사의 엔지니어가 고객 현장에 들어가 제품을 구성하고 정착시키는 방식입니다. 이 접근이 맞지 않는 조건도 함께 적었습니다. 컨설팅을 대체하지 않고 빈칸을 채우는 양식을 싣지 않는 대신, 끝까지 채운 가상 예시를 본문에 실었습니다. 06장에서 사내 구축을 선택한 경우에 2번 가이드와 연결됩니다.
2. **[VCF Private AI (PAIF) 인프라 가이드](https://github.com/JaeHoYun/vcf-private-ai).** 플랫폼 단계를 다룹니다. PAIF는 GPU, 드라이버, 모델, RAG를 표준화하는 AI 인프라에 PAIS 3.0을 합친 솔루션입니다. PAIS는 모델 서빙, RAG, 에이전트, MCP를 관리형 서비스로 제공합니다([PAIF 9.1 문서](https://techdocs.broadcom.com/us/en/vmware-cis/private-ai/foundation-with-nvidia/9-1.html), [PAIS 릴리스 노트](https://techdocs.broadcom.com/us/en/vmware-cis/private-ai/foundation-with-nvidia/9-1/private-ai-release-notes/vmware-private-ai-services-release-notes.html)). 이 가이드는 VCF 9.1.x 기반 PAIF 플랫폼의 구축과 운영을 인프라, 벡터 DB, 서빙 API, RAG, 보안과 거버넌스, 사이징과 비용, 통합 설계의 일곱 편으로 나누어 다룹니다. AI와 Kubernetes가 익숙하지 않은 인프라 담당자를 위한 입문 편인 Primer도 있습니다. 이미 AI 자산을 운영 중인 조직을 위한 자산 인벤토리, 6R 처분 판정, AI 지출 점검, 자산별 의무 이행 점검 기준은 이 가이드의 ⑤, ⑥, ⑦ 본문에 운영 기준으로 서술했습니다.
3. **[VCF Private AI 앱과 에이전트 서비스 가이드](https://github.com/JaeHoYun/vcf-private-ai-apps).** 실행 단계를 다룹니다. PAIF 플랫폼을 기반으로 LLM 앱, RAG 앱, 배치 파이프라인, 에이전트 서비스를 기획, 설계, 구축, 검증, 운영하는 방법을 서비스 수명주기 순서로 다룹니다. 어떤 업무에 적용해야 효과가 있는지와 위험 등급 판정에서 시작해, 사용자 신원 전파, 게이트웨이와 토큰 예산 소비, 문서보안이 적용된 문서의 인입, 사내 시스템 쓰기 설계, PAIS 3.0 Agent Builder와 MCP 구현, 서비스 보안 준비와 출시 심사, 운영과 퇴역까지 앱 팀이 실제로 정해야 하는 것을 다룹니다.

## 상황별 추천 순서

**전략.** 무엇이 문제이고 누가 어디서 해결할지 정하는 단계입니다. 읽는 순서는 AX 01장의 상태 유형에 따라 달라집니다.

| 상황 | 먼저 읽을 문서 | 다음 문서 |
|---|---|---|
| AI 전환을 어디서부터 시작할지 정해야 하는 기획 담당자 | [AX 00 오리엔테이션](https://github.com/JaeHoYun/enterprise-ax-methodology/blob/main/docs/00-orientation.md) → 01 출발점 판별 → 02 문제를 보는 시선 → 03 문제 정의 | 04 검증 방식 → 05 해결 경로 선택 → 06 실행 환경 선택 |
| 전체 개요만 빠르게 파악하려는 임원 | [AX 00 오리엔테이션](https://github.com/JaeHoYun/enterprise-ax-methodology/blob/main/docs/00-orientation.md)과 01–08장 첫머리의 요약 | 03 문제 정의의 3.7절 가상 예시 → 04의 4.6절 투자 판단 |
| 퍼블릭과 온프렘 가운데 어디서 운영할지, 이미 클라우드에 있는 것을 되돌릴지 정해야 하는 담당자 | [AX 06 실행 환경 선택](https://github.com/JaeHoYun/enterprise-ax-methodology/blob/main/docs/06-execution-environment.md) | Private AI 06 사이징 07의 7.6절 비교 프레임 → 07 통합 설계 08의 8.5절 온프렘 회귀 판정 |

**플랫폼.** Private AI 플랫폼을 구축하고 보호하고 산정하는 단계입니다.

| 상황 | 먼저 읽을 문서 | 다음 문서 |
|---|---|---|
| 가상화는 익숙하지만 AI와 Kubernetes는 처음인 인프라 엔지니어 | [Private AI 입문 편 Primer](https://github.com/JaeHoYun/vcf-private-ai/tree/main/00-foundations) | 01 인프라 → 06 사이징 → 07 통합 설계 |
| PAIF 플랫폼 구축과 운영을 맡은 인프라, 플랫폼팀 | [Private AI 01 인프라](https://github.com/JaeHoYun/vcf-private-ai/tree/main/01-infra) | 02 벡터 DB → 05 보안 → 06 사이징 → 07 통합 설계 |
| GPU 수량과 총소유비용(TCO)을 산정해야 하는 담당자 | [Private AI 06 사이징](https://github.com/JaeHoYun/vcf-private-ai/tree/main/06-sizing-cost) | 07 통합 설계 |

**실행.** 그 플랫폼을 기반으로 서비스 하나를 만들고 책임지는 단계입니다.

| 상황 | 먼저 읽을 문서 | 다음 문서 |
|---|---|---|
| 사내 API로 LLM, RAG 앱을 만드는 개발자 | [Private AI 03 서빙 API](https://github.com/JaeHoYun/vcf-private-ai/tree/main/03-serving-api) | 04 RAG → 앱 가이드 00–03 → 08 |
| 플랫폼을 기반으로 첫 서비스를 기획부터 출시까지 만드는 앱 팀 | [앱 가이드 00 개관](https://github.com/JaeHoYun/vcf-private-ai-apps/blob/main/docs/00-orientation.md) → 02 어디에 쓰나 | 04–07 설계 → 08–11 구축 → 12–13 검증과 출시 → 14 운영 |

위 표는 대표 상황만 정리했습니다. 그 밖의 상황은 각 가이드 README의 목차에서 해당 장을 찾을 수 있습니다. 오류 제보와 의견은 각 저장소의 Issues로 보내 주시면 됩니다.

---

> 이 GitHub 계정의 공개 가이드는 모두 비공식 문서이며 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)으로 제공됩니다. 벤더 공식 입장을 대변하지 않습니다.
>
> 플랫폼 가이드와 앱 가이드는 VCF 9.1.1 / PAIF 9.1.1 / PAIS 3.0(2026-09-03 GA)을 기준으로 합니다. 수치와 버전은 공식 릴리스 노트로 확인하고 출처를 링크했습니다. 이전 기준선인 VCF 9.1 / PAIS 2.1 문서는 두 저장소의 태그 `baseline-pais-2.1`에서 확인할 수 있습니다.
