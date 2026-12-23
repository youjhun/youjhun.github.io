---
title: 생체신호 계측과 시스템 설계의 검증 지표
description: 전극부터 아날로그 프런트엔드, ADC, 디코더, 저전력 집적회로까지 성능 지표와 측정 조건을 구분한다.
date: 2026-12-23
tags: [EMG, 생체신호, 회로, ADC, 검증]
---

> [!abstract] 한눈에
> 생체신호 계측기는 미세 신호의 보존, 포화 방지, 잡음 억제, 소비전력을 동시에 고려해야 한다. 각 단계의 성능을 입력환산 잡음, CMRR, ENOB, 연산량처럼 구분해 평가한다. 시스템 성능을 비교할 때에는 지표의 정의와 측정 조건, 시뮬레이션인지 실측인지가 같아야 한다.

## 질문

작은 전기 신호를 수집하여 디지털 출력으로 변환하는 기기에서 어느 부분이 성능을 제한하는지 확인한다. [[emg-afe-kicad|EMG 앞단 회로 시뮬레이션]]의 계측 블록과 연결되지만, 아래는 특정 보드에서 실측한 성적표가 아닌 일반적인 설계·검증 기준이다.

```text
전극 → 아날로그 프런트엔드 → ADC → 특징 추출·디코더 → 출력
  │           │               │           │
접촉·로딩   잡음·포화       분해능·대역    정확도·지연
  └────────────── 전력·발열·안전·신뢰성 ──────────────┘
```

## 데이터와 방법

### 전극과 아날로그 프런트엔드

| 지표 | 설계에서 판단하는 내용 | 함께 기록할 조건 |
| --- | --- | --- |
| 전극-피부 임피던스 (Ω) | 신호 결합, 입력 간 불균형 | 주파수, 전극 종류, 접촉 상태 |
| 입력 임피던스 (Ω, F) | 전극 로딩 및 신호 감쇠 | 차동/공통 모드, 주파수 |
| 입력환산 잡음 (µV RMS) | 미세 신호를 구분할 수 있는 정도 | 적분 대역, 입력 종단, 이득 |
| 잡음 밀도 (nV/√Hz) | 주파수에 따른 잡음, 저주파 잡음 | 주파수, 측정 조건 |
| SNR (dB) | 필요한 신호 대비 잡음 | 신호·잡음 정의, 대역 |
| CMRR (dB) | 공통 모드 간섭을 억제하는 정도 | 이득, 주파수, 입력 불균형 |
| PSRR (dB 또는 µV/V) | 공급전압 변동에 의한 입력환산 오차 | 공급전압, 주파수, 이득 |
| 이득 (V/V, dB), 이득 오차 (%) | 증폭 정도 및 목표값과 차이 | 입력 진폭, 부하, 주파수 |
| 주파수 응답 (Hz, dB) | 보존할 대역과 대역 외 감쇠 | cutoff, 통과대역 평탄도, 필터 차수 |
| 오프셋과 드리프트 (µV, µV/°C) | 기준선 변화 및 작은 신호 오차 | 온도, 시간, 입력 조건 |
| 출력 swing 및 headroom (V) | 포화가 발생하기 전 가용 진폭 | 전원, REF, 부하, 입력 공통 모드 범위 |
| THD (%, dB) | 비선형 왜곡 | 정현파 입력 크기·주파수 |
| Crosstalk (dB) | 채널 간 간섭 | 구동 채널, 인접 채널, 주파수 |

전압의 RMS 비로 SNR을 계산할 때에는 신호와 잡음을 같은 임피던스 및 같은 기준점에서 비교한다.

$$
\mathrm{SNR}_{\mathrm{dB}}=20\log_{10}\frac{V_{s,\mathrm{rms}}}{V_{n,\mathrm{rms}}},\qquad
\mathrm{CMRR}_{\mathrm{dB}}=20\log_{10}\left|\frac{A_d}{A_{cm}}\right|.
$$

CMRR은 증폭기 단독 사양과 전극을 포함한 전체 계측기의 실효값을 구분한다. 두 입력 경로의 임피던스가 다르면 공통 모드 성분이 차동 신호로 바뀔 수 있다. 입력환산 잡음 역시 소자의 잡음 밀도 수치와 일정 대역에서 적분된 전체 RMS 값을 구분해야 한다.

### ADC와 샘플링

| 지표 | 설계에서 판단하는 내용 | 함께 기록할 조건 |
| --- | --- | --- |
| Sampling frequency (Hz) | 샘플 주기와 관측 대역 | 아날로그 anti-aliasing 응답, 채널별 샘플률 |
| LSB (V), nominal resolution (bit) | 이상적인 양자화 간격 | full-scale span, 해상도, 입력환산 이득 |
| ENOB (bit) | 잡음·왜곡을 포함한 유효 분해능 | 입력 주파수·크기, fs, SINAD |
| SINAD/SNDR (dB) | 신호 대비 잡음과 왜곡의 총합 | FFT 정의, 주파수, 진폭 |
| INL/DNL (LSB) | 코드 전달 특성의 정적 비선형 | 시험 방식, full-scale 정의 |
| Acquisition/settling time (s) | 샘플 전 입력이 요구 정확도까지 안정되는 시간 | 소스 임피던스, ADC 구조, 채널 전환 |
| Dynamic range (dB) | 비왜곡 최대 신호와 잡음 사이의 범위 | 잡음 대역, 기준점, 최대 신호 정의 |
| 저지대역 감쇠 (dB), aliasing | 대역 외 성분의 접힘 | 필터 응답, 샘플링 주파수, 입력 스펙트럼 |
| Clipping rate (%) | 기록 중 포화되는 양 | 조건별 샘플 수·포화 샘플 분모 |
| 데이터율 (bit/s) | 전송·저장에 필요한 대역 | 채널 수, 샘플률, sample bit 수, 오버헤드 |

이상적인 ADC의 양자화 간격은 full-scale span을 코드 수로 나눈 값이다. 균일한 양자화 오차를 가정하면 RMS 오차는 $q/\sqrt{12}$이다.

$$
q=\frac{V_{FS}}{2^N},\qquad
\mathrm{ENOB}=\frac{\mathrm{SINAD}_{\mathrm{dB}}-1.76}{6.02}.
$$

두 번째 식은 full-scale 정현파 기준의 통상적 정의다. 실제 ADC의 유효 분해능은 정현파 측정 조건 및 입력의 크기에 따라 달라진다.

### 디코더와 임베디드 시스템

| 지표 | 설계에서 판단하는 내용 | 비교할 조건 |
| --- | --- | --- |
| Accuracy / balanced accuracy | 분류의 정확도, 클래스 불균형 | 평가 참가자·세션, class 균형 |
| Precision, recall, F1 | 오검출·미검출의 균형 | 클래스별/평균 방식 |
| Confusion matrix | 서로 혼동되는 동작 | 클래스별 표본 수와 분모 |
| RMSE, correlation | 연속 출력 오차 | 실제 기준값, 단위, 정렬 |
| CER, WPM | 필기 인식의 오류와 속도 | 텍스트 과제, 오류 정의 |
| Latency (ms), p95 | 응답 지연과 지연 상위 구간 | 센싱→출력까지, 측정 위치 |
| Parameters, MACs/FLOPs | 모델 및 계산량 | 모델, 입력 길이, 정밀도 |
| Peak RAM, model size (KB) | 디바이스의 메모리 요구 | 가중치, 활성값, 버퍼 |
| 추론 에너지 (µJ/inference) | 한 번의 처리에 필요한 에너지 | 전원, 클록, 입력, idle 처리 |
| Packet loss, throughput | 무선 전송의 신뢰성과 데이터율 | 거리, 간섭, 채널 수, 오버헤드 |

채널 수를 줄인 뒤 정확도만 비교하면 저전력 효과를 확인하기 어렵다. 실제 전극·AFE·ADC의 비활성화와 모델 경량화 효과를 분리하여 측정한다. 독립 참가자 또는 세션을 먼저 분리한 다음 채널 선택과 모델 학습을 수행한다. [[data-leakage|데이터 누수와 검증 단위]]에 검증 범위의 설명이 있다.

### 집적회로와 전체 시스템

| 지표 | 설계에서 판단하는 내용 | 비교할 조건 |
| --- | --- | --- |
| Power (µW/mW), power/channel | 소비전력과 채널당 비용 | AFE·ADC·MCU·RF 분리, 평균·피크 |
| NEF (Noise Efficiency Factor) | 증폭기 입력환산 잡음과 바이어스 전류의 관계 | 동일 정의, 대역 및 전류 범위 |
| PEF (Power Efficiency Factor) | 전원전압을 포함하는 잡음-전력 비교 | 통상 NEF²·VDD, 공급 구조와 전력 경계 |
| Area (mm²), channels/mm² | 집적도와 면적 비용 | 칩/패키지/PCB 면적 구분 |
| ADC FoM (Walden, Schreier) | 샘플링/대역과 분해능 대비 전력 효율 | FoM 공식, 샘플률/대역 및 전력 범위 |
| PVT corner, Monte Carlo, yield | 공정·전압·온도·소자 편차의 영향 | nominal·worst case, 표본 수·기준 |
| DRC/LVS/PEX | 레이아웃 규칙·회로 일치·추출 기생 성분 | 설계 검증 결과와 제조 후 실측 구분 |
| 표면 온도 상승 (°C), 누설전류 (µA) | 피부 접촉 안전의 검증 항목 | 환경, 접촉시간, 기기의 용도·승인된 기준 |
| 사용 시간 (h) | 배터리 용량 대비 실제 동작 시간 | duty cycle, 통신·추론 모드, 전압 |

NEF는 생체 신호용 증폭기의 잡음과 소비 전류를 한 지표로 묶는 방법이다. 다른 회로를 비교할 때 적분 대역 및 전류 범위가 같아야 한다. PEF는 전원전압까지 포함하는 비교 지표지만, AFE 단독 지표를 전체 무선 기기의 전력 효율로 해석하지 않는다.

## 결과

### 이득과 포화의 계산 예시

Nature(2025)의 sEMG-RD는 명목 아날로그 이득 190, ADC full-scale span 2.5 V, 입력환산 잡음 2.46 µV RMS, 채널 샘플률 2 kHz를 보고했다. 잡음은 벤치에서 차동 입력을 중간 전압으로 단락한 측정 조건이다([Extended Data Fig. 1](https://pmc.ncbi.nlm.nih.gov/articles/PMC12443603/pdf/#page=23)).

다음 계산은 논문의 수치를 참조한 별도의 가상 설계 사례다. ADC 입력 범위 0–2.5 V, 기준전압 1.25 V, 이상적 16 bit, 미세 EMG 20 µV RMS, 활동 신호와 잔류 움직임 잡음 최대 진폭이 각각 5 mV와 3 mV이며 같은 방향으로 합쳐진다고 가정한다.

| 항목 | 계산값 |
| --- | --- |
| 최악 입력 진폭 | 8 mV peak |
| 이론적 최대 이득 | 1.25 V / 8 mV = 156.25 V/V |
| 190배 출력 진폭 | 1.52 V peak, 가상 ADC 범위 초과 |
| 150배 출력 진폭 | 1.20 V peak, 여유 50 mV |
| 150배 미세 신호 | 3 mV RMS |
| 150배 입력환산 아날로그 잡음 가정 | 2.46 µV RMS, 출력 369 µV RMS |
| 아날로그 SNR | 20log10(20/2.46) ≈ 18.2 dB |
| ADC 양자화 간격 | 38.15 µV 출력, 0.254 µV 입력환산 |
| ADC 이상적 RMS 양자화 잡음 | 0.0734 µV 입력환산 (150배) |

150배는 주어진 가상의 최악 입력에서는 포화를 피하지만 입력환산 약 0.333 mV만큼의 추가 여유만 남긴다. 실제 전극 오프셋, AFE의 공통 모드 입력 범위, 출력 swing, 주파수 응답, 전원·온도에 따른 잡음, 비이상적 ADC 성능을 반영하면 설계 판단이 바뀔 수 있다.

## 한계

- 위 계산은 실제 sEMG-RD의 입력 최대치나 ADC 비트 수를 확인한 결과가 아니다. 이 노트에는 새로운 보드 실측값이 없다.
- 같은 이득으로 신호와 잡음을 증폭하는 경우 입력 SNR은 변하지 않는다. 실제 회로의 잡음은 이득 및 대역폭에 의존할 수 있다.
- 2 kHz 샘플링의 Nyquist 주파수는 1 kHz이다. 850 Hz low-pass cutoff가 있다는 사실만으로 anti-aliasing이 충분하다고 할 수 없다. 실제 저지대역 감쇠와 입력 스펙트럼을 고려한다.
- 공개 데이터 기록 재생과 실제 전극·보드의 신호 취득은 검증 대상이 다르다. 인체 연결은 연구실의 안전 절차와 승인된 시험 환경을 전제로 한다.
- 실측 비교는 지표 정의뿐 아니라 입력 진폭, 대역, 장비, 부하, 온도, 처리율, 측정 지점을 기록해야 재현할 수 있다.

## 배운 개념

- [[emg-afe-design-reasoning|EMG 회로 설계의 질문과 계산]]
- [[emg-afe-replay-validation|EMG 재생과 검증]]
- [[data-leakage|데이터 누수와 검증 단위]]

## 참고 자료

- Kaifosh, Reardon & CTRL-labs, [A generic non-invasive neuromotor interface for human-computer interaction](https://www.nature.com/articles/s41586-025-09255-w), Nature 2025.
- Texas Instruments, [INA333 datasheet](https://www.ti.com/lit/ds/symlink/ina333.pdf).
- Texas Instruments, [MSPM0 ADC Noise Analysis and Application](https://www.ti.com/lit/an/slaaeo8a/slaaeo8a.pdf), [18-Bit, 1-MSPS Data Acquisition Block Optimized for Lowest Power](https://www.ti.com/lit/ug/slau513c/slau513c.pdf).
- Hall, [Quantifying Biomedical Amplifier Efficiency: The Noise Efficiency Factor](https://bioee.ucsd.edu/papers/Quantifying%20Biomedical%20Amplifier%20Efficiency%20-%20Hall%20%28SSCM%2C%202023%29.pdf), IEEE Solid-State Circuits Magazine 2023.
- Jang et al., [A 2.2 NEF Neural-Recording Amplifier Using Discrete-Time Parametric Amplification](https://pmc.ncbi.nlm.nih.gov/articles/PMC8910781/).
- MIT OpenCourseWare, [6.374 Analysis and Design of Digital Integrated Circuits](https://ocw.mit.edu/courses/6-374-analysis-and-design-of-digital-integrated-circuits-fall-2003/).
