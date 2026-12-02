# HAEBOT / KIRO: EV 배터리 배선

[English](README.md) | **한국어**

**HAEBOT**(별칭 **KIRO**)의 전원 및 제어 배선입니다. Jetson Orin Nano, 12 V STS3215 서보를 쓰는 팔로워 팔 2개와
리더 팔 2개, 메카넘 바퀴 구동부를 갖춘 이동형 양팔 로봇이며, 전원은 VOLTON 12 V 45 Ah 리튬이온 배터리입니다.

<p align="center">
  <img src="kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_PHOTO_WIRING_01_KO.jpg" alt="전원 배선: 배터리, 퓨즈, 접촉기, 비상정지, Jetson, 퓨즈 박스, 서보 어댑터" width="900">
</p>

## 시작하기

| 하고 싶은 일 | 열어볼 파일 |
|---|---|
| 배선 확인 | [사진 배선 안내서 (PDF, 3쪽)](kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_PHOTO_WIRING_GUIDE_KO.pdf) |
| 전원·제어 구성 확인 | [블록도 (PDF)](kiro-wiring-2/ev-battery-haebot/exports/HAEBOT_EV_BLOCK_DIAGRAM_KO.pdf) |
| 부품 구매 | [자재명세서 (xlsx)](kiro-wiring-2/ev-battery-haebot/bom/해보트_EV_자재명세서_20261127_Sanjev.xlsx), 22개 항목, 약 258만 원 |
| 회로 편집 | [KiCad 프로젝트](kiro-wiring-2/ev-battery-haebot/kicad/HAEBOT_EV.kicad_pro) |
| 설계 전체 보기 | [EV 배터리 설계 README](kiro-wiring-2/ev-battery-haebot/README.ko.md) |

## 저장소 구조

```text
kiro-wiring-2/
  ev-battery-haebot/     설계: kicad, block-diagrams, exports, docs, bom, photo-wiring, tools
  shared/                회로도에서 쓰는 KiCad 심볼 라이브러리
```

이전 설계(AC/SMPS 버전, Anker SOLIX 버전), 3D 모델, 배터리 모니터는 이 저장소에서 제외했습니다. 이전 커밋에 기록이
남아 있습니다.
