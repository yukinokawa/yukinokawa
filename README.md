<p align="center">
  <img src="./header.svg" width="100%" alt="눈 내리는 강가의 풍경 위에 적힌 cinabro yukinokawa">
</p>

아주대학교 디지털미디어학과 4학년입니다. 컴퓨터 구조와 운영체제, 영상처리, 그래픽스의 원리를 코드로 구현하며 배웠습니다.<br>
SSAFY 17기 입과를 앞두고 Python과 Java, 알고리즘을 공부하고 있습니다.

## 3D Gaussian Splatting

여러 방향에서 찍은 사진으로 3D 장면을 학습해, 찍지 않은 시점의 화면을 만드는 팀 프로젝트입니다. 팀장을 맡았고, 공식 구현을 기반으로 설정 검증, 학습, 렌더링, 평가를 한 번에 실행하는 Python 파이프라인을 팀에서 구성했습니다.

| 학습한 장면을 렌더링한 결과 | 실제 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/renders/00009.png" alt="3D Gaussian Splatting으로 렌더링한 하늘색 트럭"> | <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/gt/00009.png" alt="같은 시점에서 찍은 하늘색 트럭 사진"> |

Tanks and Temples의 truck 장면을 15,000회 학습하고, 학습에 쓰지 않은 32개 시점으로 평가했습니다. 결과는 PSNR 23.10, SSIM 0.840, LPIPS 0.201입니다.

[코드와 실험 결과 보기](https://github.com/yukinokawa/3dgs_minimanimo)

## 수업과 연구실에서 만든 것

| 프로젝트 | 내용 |
|:---|:---|
| **MIPS Assembler** | C로 만든 2-Pass Assembler. Label 주소를 먼저 모은 뒤 명령어를 기계어로 변환 |
| **Cache Simulator** | I-cache와 D-cache를 모델링하고 LRU, FIFO, LFU의 Miss Rate를 비교 |
| **Virtual Memory Simulator** | 3단계 페이지 테이블과 16-entry TLB. 접근 지역성에 따른 TLB Miss와 Page Fault 분석 |
| **Fast Motion Deblurring** | Cho & Lee 논문을 C++와 OpenCV로 구현. 사진 한 장에서 Blur Kernel을 추정해 흔들림 복원 |
| **OpenGL Renderer** | Phong Shading, Normal Mapping, MIPMAP과 인터랙티브 카메라 |
| **Cloth Simulation** | 20×20 입자와 스프링으로 만든 천. Substep으로 Explicit Euler의 불안정성 완화 |

2026년 여름에는 DGIST VPI Lab 연구인턴으로 Diffusion 기반 Long Video Generation 모델을 비교 실험했습니다.

## 사용해 본 기술

![C](https://img.shields.io/badge/C-1b3048?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-1b3048?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-1b3048?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-1b3048?style=flat-square&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-4a6a85?style=flat-square&logo=opencv&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4a6a85?style=flat-square&logo=opengl&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-4a6a85?style=flat-square&logo=pytorch&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-b22c1a?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-b22c1a?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-b22c1a?style=flat-square&logo=docker&logoColor=white)
