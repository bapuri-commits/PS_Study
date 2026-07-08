---
category: math
difficulty: 
source: 
status: learning
tags: [math, number-theory, congruence, modular-arithmetic]
created: 2026-07-05
---

# 합동식 (Congruence) 기초

## 핵심 아이디어 (한 줄 요약)
> 나눗셈의 나머지가 같다는 관계를 하나의 연산 체계로 다루는 도구. a ≡ b (mod n) ⟺ n | (a - b)

## 나눗셈 정리 (Division Algorithm)
<!-- 모든 정수론의 출발점 -->
> 임의의 정수 a와 양의 정수 n에 대해, a = qn + r (0 ≤ r < n) 을 만족하는 q(몫), r(나머지)이 유일하게 존재한다.

## 정의
> a ≡ b (mod n) : a와 b를 n으로 나눈 나머지가 같다. 즉 n | (a - b).

- 예: 17 ≡ 2 (mod 5), 왜냐하면 5 | (17-2) = 15

## 핵심 성질
- **동치관계**: 반사성(a≡a) / 대칭성(a≡b ⟹ b≡a) / 추이성(a≡b, b≡c ⟹ a≡c)
- **사칙연산과 호환** (a≡b, c≡d (mod n) 일 때):
  - 덧셈/뺄셈: a±c ≡ b±d (mod n)
  - 곱셈: ac ≡ bd (mod n)
  - 거듭제곱: a^k ≡ b^k (mod n)
- 위 곱셈·거듭제곱 규칙 덕분에 여러 개의 합동식을 통째로 곱하는 논증(예: [[Fermats-Little-Theorem]] 증명)이 가능해짐

## 주의점 / 헷갈렸던 점
- **나눗셈(소거법칙)은 조건부로만 성립** — 일반적으로 ac ≡ bc (mod n) 이라고 a ≡ b (mod n) 이 항상 성립하는 건 아님
  - 반례: 2·2 ≡ 2·5 (mod 6) 이지만 (둘 다 나머지 4) 2 ≢ 5 (mod 6)
  - **정확한 형태**: gcd(c, n) = 1 일 때만 ac≡bc (mod n) ⟹ a≡b (mod n) → 증명은 [[GCD-Coprime]] 참고
  - 이 서로소 조건이 왜 필요한지가 여러 정리에서 "p가 소수여야 한다" 류의 전제 조건으로 계속 등장함

## 활용 / 관련 기법
- [[GCD-Coprime]] — 소거법칙의 근거
- [[Residue-Systems]] — 합동식을 집합 단위로 다루는 도구
- [[Fermats-Little-Theorem]] 증명의 언어적 기반

## 관련 개념
- [[GCD-Coprime]]
- [[Residue-Systems]]
