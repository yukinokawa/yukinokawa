<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/header-night.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/header.svg" width="100%" alt="눈 내리는 강가의 풍경 위에 적힌 cinabro yukinokawa"></picture>
</p>

## Projects

### [3D Gaussian Splatting](https://github.com/yukinokawa/3dgs_minimanimo)

3DGS를 기반으로 데이터 검증, 설정 관리, 학습, 렌더링, 평가를 연결하는 실험 파이프라인을 Python으로 만든 팀 프로젝트입니다.

| 렌더링 결과 | 실제 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/renders/00009.png" alt="3D Gaussian Splatting으로 렌더링한 하늘색 트럭"> | <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/gt/00009.png" alt="같은 시점에서 찍은 하늘색 트럭 사진"> |

<p align="center">
  공개 데이터셋 Tanks and Temples의 truck 장면, 15,000 iterations<br>
  <b>PSNR ↑</b> 23.10 dB &nbsp;|&nbsp; <b>SSIM ↑</b> 0.8398 &nbsp;|&nbsp; <b>LPIPS ↓</b> 0.2008
</p>

### [조선 왕위 쟁탈전](https://github.com/yukinokawa/the-king-of-Joseon)

이미지 한 장으로 AI가 관상 카드를 만들고, 그 카드로 왕위를 겨루는 웹 게임입니다. 기획부터 배포까지 혼자 진행했습니다.

| 시작 | AI가 만든 관상 카드 | 역모 결과 |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/home.png" width="254" alt="왕과 신하들이 있는 시작 화면"> | <img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/card.png" width="254" alt="표정, 포즈, 소품의 점수가 적힌 관상 카드"> | <img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/duel.png" width="254" alt="도전자와 왕의 점수를 비교한 역모 결과"> |

<p align="center">
  Next.js, TypeScript, Gemini API, Neon(Postgres), Vercel<br>
  <a href="https://joseon-vercel.vercel.app"><b>배포된 게임 해 보기</b></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/moonset-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/evening-light.svg" width="100%" alt=""></picture>
</p>

## Other Projects

<p align="center">
  <a href="https://github.com/yukinokawa/computer-architecture/tree/main/cache-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cache-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cache-light.svg" width="277" alt="Cache Simulator의 D-cache miss rate 막대그래프. LRU 0.474, FIFO 0.548, LFU 0.423"></picture></a>
  <a href="https://github.com/yukinokawa/operating-systems/tree/main/cpu-scheduling-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cpu-scheduling-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cpu-scheduling-light.svg" width="277" alt="CPU Scheduling Simulator의 실행 순서. 긴 프로세스가 연속으로 기다린 최대 시간은 STCF 24, Aging 5"></picture></a>
  <a href="https://github.com/yukinokawa/operating-systems/tree/main/virtual-memory-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/virtual-memory-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/virtual-memory-light.svg" width="277" alt="Virtual Memory Simulator의 TLB miss rate 막대그래프. Zipf 1.5에서 LRU가 RR보다 22% 낮음"></picture></a>
</p>

**Systems**

- **[MIPS Assembler](https://github.com/yukinokawa/computer-architecture/tree/main/mips-assembler)**: C 기반 2-pass assembler, 레이블 주소 수집과 기계어 변환
- **[Cache Simulator](https://github.com/yukinokawa/computer-architecture/tree/main/cache-simulator)**: I-cache와 D-cache를 모델링해 LRU, FIFO, LFU의 Miss Rate 비교
- **[Mini Shell](https://github.com/yukinokawa/operating-systems/tree/main/mini-shell)**: fork와 execvp로 명령 실행, 최대 2개의 pipe 연결, cd와 alias 처리
- **[CPU Scheduling Simulator](https://github.com/yukinokawa/operating-systems/tree/main/cpu-scheduling-simulator)**: SJF, STCF, Aging 정책 구현, 선점과 우선순위 계산
- **[Virtual Memory Simulator](https://github.com/yukinokawa/operating-systems/tree/main/virtual-memory-simulator)**: 3단계 페이지 테이블과 16-entry TLB, Miss와 Page Fault 분석

**Java**

- **[Java Programming](https://github.com/yukinokawa/java-programming)**: Java 실습, Swing 재생 오류 수정과 socket 기반 다중 client 채팅 구현

**Database**

- **[Top-k Query](https://github.com/yukinokawa/database/tree/main/topk-query)**: Fagin, TA, NRA 구현, 정렬된 리스트를 일부만 읽어 전체 탐색과 access 수 비교

**Vision**

- **Fast Motion Deblurring**: Cho & Lee 논문을 C++로 구현, Blur Kernel 추정과 영상 복원

**Graphics**

- **OpenGL Renderer**: Phong Shading, Normal Mapping, MIPMAP, 인터랙티브 카메라
- **Cloth Simulation**: 20×20 입자-스프링 모델, Substep으로 Explicit Euler 안정화

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/daybreak-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/moonrise-light.svg" width="100%" alt=""></picture>
</p>

## Tech Stack

<table>
  <tr>
    <th align="left" width="200">Languages</th>
    <td width="646">
      <img src="https://img.shields.io/badge/Java-1b3048?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
      <img src="https://img.shields.io/badge/Python-1b3048?style=flat-square&logo=python&logoColor=white" alt="Python">
      <img src="https://img.shields.io/badge/C-1b3048?style=flat-square&logo=c&logoColor=white" alt="C">
      <img src="https://img.shields.io/badge/C%2B%2B-1b3048?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
      <img src="https://img.shields.io/badge/GLSL-1b3048?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTEyIDJMMS41MDAgMjFoMjF6TTEyIDYuMjAwVjE5SDV6IiBmaWxsLXJ1bGU9ImV2ZW5vZGQiLz48L3N2Zz4%3D" alt="GLSL">
    </td>
  </tr>
  <tr>
    <th align="left">Libraries &amp; APIs</th>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-4a6a85?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
      <img src="https://img.shields.io/badge/OpenCV-4a6a85?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV">
      <img src="https://img.shields.io/badge/OpenGL-4a6a85?style=flat-square&logo=opengl&logoColor=white" alt="OpenGL">
    </td>
  </tr>
  <tr>
    <th align="left">Database</th>
    <td>
      <img src="https://img.shields.io/badge/MySQL-4a6a85?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTEyIDJDNyAyIDMgMy42IDMgNS41UzcgOSAxMiA5czktMS42IDktMy41UzE3IDIgMTIgMnpNMyA4LjNWMTJjMCAxLjkgNCAzLjUgOSAzLjVzOS0xLjYwMCA5LTMuNTAwVjguMzAwQzE5LjIwMCA5LjkwMCAxNS44MDAgMTAuODAwIDEyIDEwLjgwMFM0LjgwMCA5LjkwMCAzIDguMzAwek0zIDE0LjgwMHYzLjcwMEMzIDIwLjQwMCA3IDIyIDEyIDIyczktMS42MDAgOS0zLjUwMHYtMy43MDBjLTEuODAwIDEuNjAwLTUuMjAwIDIuNTAwLTkgMi41MDBzLTcuMjAwLS45LTktMi41MDB6Ii8%2BPC9zdmc%2B" alt="MySQL">
    </td>
  </tr>
  <tr>
    <th align="left">Tools</th>
    <td>
      <img src="https://img.shields.io/badge/Git-b22c1a?style=flat-square&logo=git&logoColor=white" alt="Git">
      <img src="https://img.shields.io/badge/Docker-b22c1a?style=flat-square&logo=docker&logoColor=white" alt="Docker">
    </td>
  </tr>
  <tr>
    <th align="left">Environment</th>
    <td>
      <img src="https://img.shields.io/badge/macOS-b22c1a?style=flat-square&logo=apple&logoColor=white" alt="macOS">
      <img src="https://img.shields.io/badge/Linux-b22c1a?style=flat-square&logo=linux&logoColor=white" alt="Linux">
    </td>
  </tr>
</table>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/footer-dawn.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/footer.svg" width="100%" alt="눈 내리는 강가"></picture>
</p>
