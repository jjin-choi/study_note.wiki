------------------------
§ Chapter 2. 암호 기술
------------------------

### 01. 암호의 역사 
 - 암호문을 보낸 사람과 받은 사람은 동일한 키를 가지고 있어야 하며, 이런 목적의 키를 비밀키 (Secret key) 혹은 대칭키 (Symmetric key) 라고 함. 
   + 비밀키를 가진 사람만이 암호를 풀 수 있으므로 비밀키를 안전하게 전달해야 하는 근본적인 문제가 있음. 
   + 현대 암호는 비대칭키 (Asymmetric key) 혹은 공개키 (Public key) 방식을 사용 
   + 공개키 방식은 키를 전달할 필요가 없기 때문에 대칭키 방식의 문제점을 해결할 수 있다.

### 02. 암호문의 요건
 - 안전한 암호문을 위해서는 혼돈 (Confusion) 과 확산 (Diffusion) 과정을 여러 번 반복 (Rounding) 
   + 혼돈 (Confusion) : 원문과 암호문의 관계는 모호해야 함. 
   + 확산 (Diffusion) : 원문의 특정 위치에 있는 내용은 암호문의 여러 위치에 영향을 미쳐야 함. 

### 03. 대칭키 기반 암호 기술
 - 동작 방식
   + Block cipher : 문서를 여러 개의 블록으로 나눈 다음 블록 단위로 키를 적용
   + Stream cipher : 원문이 실시간 데이터인 경우 (ex. 음성 통화 내용, 휴대폰과 기지국 사이의 신호 전달 등) 
 - 블록 암호 방식 (Block cipher) 
   + Electronic Code Book (ECB) : 원문 블록과 암호문 블록이 서로 일대일 대응
     * 병렬 처리 가능하지만 확산 과정이 없으므로 안전하지 못함. 
   + Cipher Block Chaining (CBC) : 원문 블록과 암호문 블록이 일대일로 대응하지 않음 
     * ex) 암호문 블록이 다시 피드백 되어 다음 원문 블록에 반영.
 - Advanced Encryption Standard (AES) 알고리즘   
   + 치환-전치 구조 (Substitution-Permutation Network, SPN)
     * Substitution 은 혼돈 기능
     * Permutation 은 확산 기능 
     * 표준으로는 128 비트 키가 사용되고 치환과 확산 과정을 총 10번 반복 (10 round) 한다. 
     * 비트코인 코어 프로그램에서는 지갑을 암호화 할 때 256 비트의 AES 알고리즘 (CBC 모드) 사용.

### 04. 대칭키 암호 절차 실습 
 


































## 
https://inor.tistory.com/41

## 
http://www.kiri.or.kr/pdf/%EC%97%B0%EA%B5%AC%EC%9E%90%EB%A3%8C/%EC%97%B0%EA%B5%AC%EB%B3%B4%EA%B3%A0%EC%84%9C/nre2018-24_02.pdf
 - hash function
 - merkle trees 
 (https://decentralizedthoughts.github.io/2020-12-22-what-is-a-merkle-tree/)
 (https://101blockchains.com/merkle-trees/)
 (https://www.banksalad.com/contents/%EC%89%BD%EA%B2%8C-%EC%84%A4%EB%AA%85%ED%95%98%EB%8A%94-%EB%B8%94%EB%A1%9D%EC%B2%B4%EC%9D%B8-%EB%A8%B8%ED%81%B4%ED%8A%B8%EB%A6%AC-Merkle-Trees-%EB%9E%80-ilULl)

## course
https://www.simplilearn.com/learn-blockchain-basics-skillup?utm_source=frs&utm_medium=skillup-home-banner&utm_campaign=frs-skillup-home-promotion

https://www.coursera.org/specializations/blockchain
https://www.coursera.org/learn/blockchain-basics#syllabus
https://www.coursera.org/learn/decentralized-apps-on-blockchain?specialization=blockchain