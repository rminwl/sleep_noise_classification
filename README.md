# Real-Time Sound Classification System

Arduino Nano 33 BLE를 활용하여 실시간으로 음성 데이터를 수집하고, FFT 기반 특징 추출과 SVM 모델을 통해 소리를 분류하는 시스템입니다.

센서 입력부터 신호 처리, 분류 결과 출력까지 전체 데이터 처리 파이프라인을 설계하는 것을 목표로 개발하였습니다.

---

## 1. Project Goal

- 마이크 입력 신호를 실시간으로 처리하는 구조 이해
- 주파수 영역 기반 특징 추출 구현
- 경량 모델을 임베디드 환경에서 실행
- 메모리 제약 환경에서 효율적인 데이터 처리 설계

---

## 2. System Overview

1. PDM 마이크를 통해 음성 데이터 수집
2. 1초 단위 버퍼 구성
3. FFT 수행 (1024 sample)
4. 5-band 에너지 특징 추출
5. One-vs-Rest SVM 모델을 이용한 분류
6. 결과 Serial Monitor로 출력

---

## 3. Tech Stack

- Language: C / C++
- Hardware: Arduino Nano 33 BLE
- Signal Processing: FFT
- Feature Extraction: 5-band log energy
- Machine Learning: SVM (MATLAB에서 학습 후 헤더 파일로 변환)

---

## 4. Implemented Features

- 16kHz 샘플링 기반 음성 수집
- Hann Window 적용
- 1024-point FFT 계산
- 주파수 대역별 에너지 계산
- 3클래스 분류 (silence / speaking / snoring)
- 실시간 분류 결과 출력

---

## 5. Design Considerations

- 메모리 사용량을 고려한 버퍼 관리
- 실시간 처리를 위한 고정 길이 프레임 구성
- 연산량을 줄이기 위한 특징 차원 축소
- 모델을 헤더 파일 형태로 포함하여 경량화

---

## 7. Future Improvements

- BLE 기반 결과 전송
- 모델 최적화 및 경량화
- 배터리 사용 환경에서의 성능 테스트
- 다양한 환경 데이터 추가 수집 및 재학습
