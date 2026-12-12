---
title: "[사내] 전방 영상 인식 및 제어 시뮬레이션 환경 구성"
stack: [CarMaker, Python, Detectron2, Docker, WSL2]
post_no: 5
period: "Jul 2025 - Dec 2025"
partner: "IPG Automotive Korea"
role: [실시간 전방 영상 인식 및 제어 파이프라인 구현]
detail: true
---

## Role

1인 사내 프로젝트로 아래 과정을 모두 수행하였다.

- 자율주행을 위한 카메라 기반 딥러닝 모델 학습과 추론을 위한 Docker 컨테이너 환경 구성
- 대용량 데이터셋 register와 mapper 구현 및 모델 학습
- CarMaker(차량 주행 시뮬레이션)으로부터 전방 영상을 실시간으로 취득하여 오브젝트 인식(learning-based)
- 인식 결과에 따른 차량 제어(rule-based)

<video src="/assets/video/pjt-5-cam-rec-ctrl/foggy_30m_passed.mp4" controls muted playsinline></video>

*안개 조건 시나리오에서 실시간 인식 결과에 따라 차량을 제어하는 장면*

## Goal

사내에는 CarMaker 주행 시뮬레이션의 전방 영상을 딥러닝 모델로 추론하고 학습하는 프로세스가 존재하지 않았다. End-to-End 자율주행에 대한 고객사의 관심이 높아지면서 고객사 데모 또는 전시 등을 위해 사내에서 자체적으로 프로세스에 대해 연구하고 적용할 필요성이 대두되었다. 이 프로젝트는 영상 인식부터 차량 제어까지 이어지는 시뮬레이션 환경을 사내에 구축하는 것을 목표로 하였다.

## System

사내에는 영상 인식과 관련된 자료가 거의 없었으므로 딥러닝 학습과 추론 환경을 구축하는 일부터 시작하였다.

- 추론 환경: Docker 컨테이너에 META의 Detectron2 프레임워크를 구성하여 객체 인식 환경을 구축하였다.
- 실시간 인지와 제어: CarMaker의 전방 영상을 실시간으로 입력받아 딥러닝 모델이 객체를 추론한다. 검출된 객체 정보를 바탕으로 차량의 가감속을 제어하여 인지에서 제어로 이어지는 파이프라인을 구현하였다.
- 학습 환경: Zenseact Open Dataset(ZOD)을 Detectron2에 mapping하고 registering하는 커스텀 파이프라인을 구축하였다. 또한 객체의 3D box를 회귀하는 head의 학습을 시도하였다.

![CarMaker 전방 영상에 대한 Detectron2의 객체 인식 결과](/assets/img/pjt-5-cam-rec-ctrl/MovieNX3.png)

*CarMaker 전방 영상에 대한 Detectron2의 객체 인식 결과*

## Result

- 사내 최초로 딥러닝 모델을 이용한 실시간 전방 객체 인식 및 제어 환경과 모델 학습 환경을 구현하였다.
- 고객사의 ISO 21448(SOTIF) 대응 요구가 늘어나는 상황에서 이 환경을 사내 예시 자료로 활용하였다. 이 자료는 동료들이 SOTIF 개념과 고객사의 SOTIF 활동을 이해하는 데 도움이 되었다.

## Key Takeaways

딥러닝 추론과 학습 환경을 구성하고 가상 시뮬레이션과 연동하여 차량을 제어하기까지의 전 과정을 다루는 역량을 쌓았다. 특히 새로운 분야에 도전할 때 환경을 직접 구축하고 문제를 해결하며 스스로 학습하는 방법을 체득하였다.
