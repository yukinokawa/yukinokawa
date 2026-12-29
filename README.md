<p align="center">
  <img src="./header.svg" width="100%" alt="눈 내리는 강가의 풍경 위에 적힌 cinabro yukinokawa">
</p>

## About Me

컴퓨터 구조·운영체제와 컴퓨터비전·그래픽스 프로젝트를 통해 소프트웨어의 동작 원리를 학습했습니다. 현재 Java를 공부하며 백엔드 개발로 역량을 확장하고 있습니다.

- **아주대학교** 디지털미디어학과
- **DGIST VPI Lab** 연구인턴 (2026.07) — 영상 생성 결과의 배경 일관성 및 객체 움직임 분석
- **SSAFY** 17기 입과 예정

## Featured Project

### [3D Gaussian Splatting](https://github.com/yukinokawa/3dgs_minimanimo)

공식 3DGS 구현을 기반으로 데이터 검증, 설정 관리, 학습·렌더링·평가를 연결하는 실험 파이프라인을 Python으로 구성했습니다.

| 렌더링 결과 | 실제 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/renders/00009.png" alt="3D Gaussian Splatting으로 렌더링한 하늘색 트럭"> | <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/gt/00009.png" alt="같은 시점에서 찍은 하늘색 트럭 사진"> |

| Iterations | PSNR ↑ | SSIM ↑ | LPIPS ↓ |
|:---:|:---:|:---:|:---:|
| 15,000 | 23.10 dB | 0.8398 | 0.2008 |

[소스 코드 및 실험 결과 보기](https://github.com/yukinokawa/3dgs_minimanimo)

## Projects

| 분야 | 프로젝트 | 주요 구현 및 분석 |
|:---|:---|:---|
| Computer Architecture | **MIPS Assembler** | C 기반 2-pass assembler로 레이블 주소 수집 및 명령어의 기계어 변환 |
| Computer Architecture | **Cache Simulator** | I-cache·D-cache 모델링 및 LRU·FIFO·LFU 정책별 Miss Rate 비교 |
| Operating Systems | **Virtual Memory Simulator** | 3단계 페이지 테이블·16-entry TLB 구현 및 접근 지역성에 따른 TLB Miss·Page Fault 분석 |
| Computer Vision | **Fast Motion Deblurring** | Cho & Lee 논문을 C++·OpenCV로 구현하여 단일 영상의 Blur Kernel 추정 및 영상 복원 |
| Computer Graphics | **OpenGL Renderer** | Phong Shading, Normal Mapping, MIPMAP 및 인터랙티브 카메라 구현 |
| Computer Graphics | **Cloth Simulation** | 20×20 입자-스프링 모델 및 Substep을 이용한 Explicit Euler 적분 안정성 개선 |

## Tech Stack

**Languages**

![C](https://img.shields.io/badge/C-1b3048?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-1b3048?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-1b3048?style=flat-square&logo=python&logoColor=white)

**Libraries & APIs**

![OpenCV](https://img.shields.io/badge/OpenCV-4a6a85?style=flat-square&logo=opencv&logoColor=white)
![OpenGL](https://img.shields.io/badge/OpenGL-4a6a85?style=flat-square&logo=opengl&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-4a6a85?style=flat-square&logo=pytorch&logoColor=white)

**Development Environment**

![Linux](https://img.shields.io/badge/Linux-b22c1a?style=flat-square&logo=linux&logoColor=white)
![Git](https://img.shields.io/badge/Git-b22c1a?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-b22c1a?style=flat-square&logo=docker&logoColor=white)

**Currently Learning**

![Java](https://img.shields.io/badge/Java-1b3048?style=flat-square&logo=openjdk&logoColor=white)
