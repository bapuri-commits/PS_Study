---
category: math
difficulty: 
source: 
status: learning
tags: [math, number-theory, gcd, coprime, bezout, prime]
created: 2026-07-05
---

# 최대공약수 · 서로소 · 소수의 성질

## 핵심 아이디어 (한 줄 요약)
> 두 수의 "공통 인수"를 다루는 도구. 서로소(gcd=1)라는 조건이 [[Congruence-Basics|합동식의 소거법칙(나눗셈)]]을 가능하게 하는 핵심 열쇠.

## 최대공약수(GCD)와 서로소
- **최대공약수** gcd(a, b): a와 b를 동시에 나누는 가장 큰 양의 정수
- **서로소(coprime)**: gcd(a, b) = 1, 즉 공통 인수가 1밖에 없는 경우

## 베주 항등식 (Bézout's Identity)
> gcd(a, b) = d 이면, ax + by = d 를 만족하는 정수 x, y가 존재한다.

특히 gcd(a, b) = 1 이면 **ax + by = 1** 을 만족하는 x, y가 존재 → 아래 소거법칙 증명의 핵심 도구.

## 소수(Prime)와 유클리드 보조정리
> 1보다 큰 정수 p가 1과 자기 자신 외에 다른 양의 약수를 갖지 않을 때, p를 소수라 한다.

**핵심 성질 (유클리드 보조정리)**:
> p가 소수이고 p | ab 이면, p | a 또는 p | b 이다.

이 성질 덕분에 예를 들어 (p-1)! 은 소수 p로 나누어지지 않는다는 것을 알 수 있음 ([[Fermats-Little-Theorem]] 증명에서 사용).

## 이 개념들이 왜 중요한가: 합동식 소거법칙의 증명
> gcd(c, n) = 1 일 때만, ac ≡ bc (mod n) ⟹ a ≡ b (mod n)

- 증명: ac ≡ bc (mod n) ⟹ n | c(a-b). gcd(c,n)=1 이므로 베주 항등식에 의해 cx+ny=1인 x,y가 존재 → 양변에 (a-b)를 곱해 전개하면 n이 (a-b)를 나눔을 보일 수 있음 → a ≡ b (mod n).
- 이것이 [[Congruence-Basics]]에서 "나눗셈은 조건부"라고 한 조건의 정체.

## 소수가 갖는 특수한 성질 (왜 p여야 하는가)
- n이 소수 p이면 {1, 2, ..., p-1} 안의 모든 원소가 p와 서로소 → [[Residue-Systems|기약잉여계]]가 통째로 {1,...,p-1}이 됨
- n이 합성수이면 이 성질이 깨짐 (예: n=8이면 2,4,6은 8과 서로소가 아님)

## 활용 / 관련 기법
- [[Congruence-Basics]] — 소거법칙의 전제 조건
- [[Residue-Systems]] — 기약잉여계 정의에 직결
- [[Fermats-Little-Theorem]]
- [[Miller-Rabin]] / [[Pollards-Rho]] (gcd 연산 자체가 알고리즘 핵심)

## 관련 개념
- [[Congruence-Basics]]
- [[Residue-Systems]]
