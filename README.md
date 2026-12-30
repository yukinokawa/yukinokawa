<p align="center">
  <img src="./header.svg" width="100%" alt="눈 내리는 강가의 풍경 위에 적힌 cinabro yukinokawa">
</p>

## Featured Project

### [3D Gaussian Splatting](https://github.com/yukinokawa/3dgs_minimanimo)

공식 3DGS 구현을 기반으로 데이터 검증, 설정 관리, 학습, 렌더링, 평가를 연결하는 실험 파이프라인을 Python으로 만든 팀 프로젝트입니다. 팀장을 맡았습니다.

| 렌더링 결과 | 실제 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/renders/00009.png" alt="3D Gaussian Splatting으로 렌더링한 하늘색 트럭"> | <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/gt/00009.png" alt="같은 시점에서 찍은 하늘색 트럭 사진"> |

<p align="center">
  공개 데이터셋 Tanks and Temples의 truck 장면, 15,000 iterations<br>
  <b>PSNR ↑</b> 23.10 dB &nbsp;|&nbsp; <b>SSIM ↑</b> 0.8398 &nbsp;|&nbsp; <b>LPIPS ↓</b> 0.2008
</p>

## Other Projects

| 분야 | 프로젝트 | 주요 구현 및 분석 |
|:---|:---|:---|
| Systems | **MIPS&nbsp;Assembler** | C 기반 2-pass assembler, 레이블 주소 수집과 기계어 변환 |
| | **Cache&nbsp;Simulator** | I-cache와 D-cache를 모델링해 LRU, FIFO, LFU의 Miss Rate 비교 |
| | **Virtual&nbsp;Memory&nbsp;Simulator** | 3단계 페이지 테이블과 16-entry TLB, Miss와 Page Fault 분석 |
| Vision | **Fast&nbsp;Motion&nbsp;Deblurring** | Cho & Lee 논문을 C++로 구현, Blur Kernel 추정과 영상 복원 |
| Graphics | **OpenGL&nbsp;Renderer** | Phong Shading, Normal Mapping, MIPMAP, 인터랙티브 카메라 |
| | **Cloth&nbsp;Simulation** | 20×20 입자-스프링 모델, Substep으로 Explicit Euler 안정화 |

## Tech Stack

<table>
  <tr>
    <th align="left">Languages</th>
    <td>
      <img src="https://img.shields.io/badge/Java-1b3048?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
      <img src="https://img.shields.io/badge/Python-1b3048?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/C%2B%2B-1b3048?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
    </td>
  </tr>
  <tr>
    <th align="left">Libraries &amp; APIs</th>
    <td>
      <img src="https://img.shields.io/badge/OpenCV-4a6a85?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
      <img src="https://img.shields.io/badge/OpenGL-4a6a85?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL">
      <img src="https://img.shields.io/badge/PyTorch-4a6a85?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
    </td>
  </tr>
  <tr>
    <th align="left">Environment</th>
    <td>
      <img src="https://img.shields.io/badge/Linux-b22c1a?style=flat-square&logo=linux&logoColor=white" alt="Linux">
      <img src="https://img.shields.io/badge/Git-b22c1a?style=flat-square&logo=git&logoColor=white" alt="Git">
      <img src="https://img.shields.io/badge/Docker-b22c1a?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
  </tr>
</table>
