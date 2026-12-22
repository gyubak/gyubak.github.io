---
layout: home
title: About
permalink: /

# 이름 아래 한 문단 소개는 맨 아래 본문에 씁니다.
display_name: 박규현 # 크게 보일 이름 (비우면 사이트 제목)
display_name_en: Gyuhyeon Bak # 옆에 회색으로 보일 영문 이름 (필요 없으면 지우세요)
photo: /assets/img/pfp.jpg # 소개 오른쪽에 보일 프로필 사진 (필요 없으면 지우세요)
demo: /assets/img/yesman/demo_fig3_front.jpg # 데모 GIF·영상·이미지 경로
# demo_caption: "VLM의 잘못된 high-level decision으로 늦은 우회전을 지시하자 주황색 경로의 planner는 그 결정을 따라 교통섬으로 향하고 파란색 경로의 planner는 human driver처럼 회전한다."

interests:
  - title: Reasoning-Action Consistency
    text: VLM이 서술한 판단과 실제로 내린 결정이 일치하는지 측정한다
    stack: [VLM, VLA]
  - title: Decision Verification
    text: planner가 VLM의 결정을 따르기 전에 실행할 수 있는 결정인지 검증하게 한다
    stack: [Latent TransFuser, DiT, NAVSIM]
  - title: World Model
    text: 결정을 따랐을 때의 미래를 예측하여 검증의 근거로 사용한다
    stack: [Mamba, GRU]
---

자율주행과 로보틱스에서 행동을 결정하는 두뇌를 연구합니다. 특히 모델이 입력받은 결정을 행동으로 옮기기 전에 검증하는 방법에 관심이 있습니다. 좋은 두뇌란 지시를 충실히 따르는 모델보다 따랐을 때의 결과를 예측하여 실행할 수 없는 결정을 거부하는 모델이라고 생각합니다. 이를 위해 행동의 결과를 예측하는 world model과 추론을 행동으로 일관되게 옮기는 학습 방법을 연구합니다. 또한 그 방법이 실제로 더 안전한 결정으로 이어지는지를 통제된 실험으로 확인합니다.
