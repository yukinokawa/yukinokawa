<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/header-night.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/header.svg" width="100%" alt="눈 내리는 강가의 풍경 위에 적힌 minhyukseo yukinokawa"></picture>
</p>

<p align="center">
  <b>Software Development · Computer Vision · Computer Graphics</b><br>
  소프트웨어의 동작 원리를 이해하고, 직접 구현하며 결과를 검증합니다.
</p>

## Selected Projects

### [조선 왕위 쟁탈전](https://github.com/yukinokawa/the-king-of-Joseon)

이미지 한 장을 AI 관상 카드로 변환하고, 카드로 왕위를 겨루는 웹 게임입니다. 기획부터 배포까지 단독으로 진행했습니다.

- AI 응답이 실패하거나 2.5초를 초과하면 다른 모델에도 요청
- PostgreSQL을 사용한 방명록 데이터 저장

`Next.js` `TypeScript` `Gemini API` `Neon(Postgres)` `Vercel`

<a href="https://joseon-vercel.vercel.app"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/play.svg" width="176" alt="배포된 게임 해 보기"></a>

<table>
  <thead>
  <tr>
    <th width="282">시작</th>
    <th width="282">관상 카드</th>
    <th width="282">역모 결과</th>
  </tr>
  </thead>
  <tbody>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/home.png" width="200" alt="왕과 신하들이 있는 시작 화면"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/card.png" width="200" alt="표정, 포즈, 소품의 점수가 적힌 관상 카드"></td>
    <td align="center"><img src="https://raw.githubusercontent.com/yukinokawa/the-king-of-Joseon/main/docs/images/duel.png" width="200" alt="도전자와 왕의 점수를 비교한 역모 결과"></td>
  </tr>
  </tbody>
</table>

### [3D Gaussian Splatting](https://github.com/yukinokawa/3dgs_minimanimo)

3D Gaussian Splatting 기반의 3D 재구성 팀 프로젝트입니다. 데이터 검증부터 설정 관리, 학습, 렌더링, 평가까지 연결하는 Python 실험 파이프라인을 구현했습니다.

`Python` `PyTorch` `CUDA`

| 렌더링 결과 | 실제 사진 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/renders/00009.png" alt="3D Gaussian Splatting으로 렌더링한 하늘색 트럭"> | <img src="https://raw.githubusercontent.com/yukinokawa/3dgs_minimanimo/main/outputs/final_result/gt/00009.png" alt="같은 시점에서 찍은 하늘색 트럭 사진"> |

<p align="center">
  공개 데이터셋 Tanks and Temples의 truck 장면, 15,000 iterations<br>
  <b>PSNR&nbsp;↑</b>&nbsp;23.10&nbsp;dB &emsp; <b>SSIM&nbsp;↑</b>&nbsp;0.8398 &emsp; <b>LPIPS&nbsp;↓</b>&nbsp;0.2008
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/moonset-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/evening-light.svg" width="100%" alt=""></picture>
</p>

## Technical Projects

<p align="center">
  <a href="https://github.com/yukinokawa/java-programming/tree/main/simple-chat"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/simple-chat-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/simple-chat-light.svg" width="418" alt="Simple Chat의 구조. client마다 server thread를 하나씩 만들고, 모든 thread가 synchronized로 보호한 writers 목록을 함께 사용"></picture></a>
  <a href="https://github.com/yukinokawa/database/tree/main/topk-query"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/topk-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/topk-light.svg" width="418" alt="Top-k Query에서 TA가 top-5를 찾으려고 읽은 값의 비율. 2차원 2.9%, 3차원 13.6%, 4차원 28.0%, 5차원 49.5%"></picture></a>
  <a href="https://github.com/yukinokawa/computer-architecture/tree/main/cache-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cache-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cache-light.svg" width="418" alt="Cache Simulator의 D-cache miss rate 막대그래프. LRU 0.474, FIFO 0.548, LFU 0.423"></picture></a>
  <a href="https://github.com/yukinokawa/operating-systems/tree/main/cpu-scheduling-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cpu-scheduling-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cpu-scheduling-light.svg" width="418" alt="CPU Scheduling Simulator의 실행 순서. 긴 프로세스가 연속으로 기다린 최대 시간은 STCF 24, Aging 5"></picture></a>
  <a href="https://github.com/yukinokawa/operating-systems/tree/main/virtual-memory-simulator"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/virtual-memory-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/virtual-memory-light.svg" width="418" alt="Virtual Memory Simulator의 TLB miss rate 막대그래프. Zipf 1.5에서 LRU가 RR보다 22% 낮음"></picture></a>
  <a href="https://github.com/yukinokawa/computer-vision/tree/main/cifar100-skip-connection"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cifar100-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/cifar100-light.svg" width="418" alt="CIFAR-100 test accuracy 변화. 15 epoch 뒤 skip connection이 있으면 61.4%, 없으면 53.2%"></picture></a>
</p>

- **[Java Programming](https://github.com/yukinokawa/java-programming)** `Java`<br>실습 모음, Swing 재생 오류 수정과 socket 기반 다중 client 채팅 구현
- **[MIPS Assembler](https://github.com/yukinokawa/computer-architecture/tree/main/mips-assembler)** `C`<br>2-pass assembler, 레이블 주소 수집과 기계어 변환
- **[Mini Shell](https://github.com/yukinokawa/operating-systems/tree/main/mini-shell)** `C`<br>fork와 execvp로 명령 실행, 최대 2개의 pipe 연결, cd와 alias 처리
- **[Fast Motion Deblurring](https://github.com/yukinokawa/computer-vision/tree/main/fast-motion-deblurring)** `C++`<br>Cho & Lee 논문 구현, Blur Kernel 추정과 영상 복원
- **[Shading Models](https://github.com/yukinokawa/computer-graphics)** `GLSL`<br>Gooch Shading, GGX 기반 Specular BRDF, Diffuse BRDF, 구 면적광 근사 구현

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/daybreak-dark.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/moonrise-light.svg" width="100%" alt=""></picture>
</p>

## Tech Stack

<table>
  <tr>
    <th align="left" width="200">Languages</th>
    <td width="646">
      <img src="https://img.shields.io/badge/Java-b22c1a?style=flat-square&logo=openjdk&logoColor=white" height="22" alt="Java">
      <img src="https://img.shields.io/badge/Python-b22c1a?style=flat-square&logo=python&logoColor=white" height="22" alt="Python">
      <img src="https://img.shields.io/badge/C-b22c1a?style=flat-square&logo=c&logoColor=white" height="22" alt="C">
      <img src="https://img.shields.io/badge/C%2B%2B-b22c1a?style=flat-square&logo=cplusplus&logoColor=white" height="22" alt="C++">
      <img src="https://img.shields.io/badge/TypeScript-b22c1a?style=flat-square&logo=typescript&logoColor=white" height="22" alt="TypeScript">
    </td>
  </tr>
  <tr>
    <th align="left">Web</th>
    <td>
      <img src="https://img.shields.io/badge/Next.js-4a6a85?style=flat-square&logo=nextdotjs&logoColor=white" height="22" alt="Next.js">
      <img src="https://img.shields.io/badge/Gemini%20API-4a6a85?style=flat-square" height="22" alt="Gemini API">
      <img src="https://img.shields.io/badge/Vercel-4a6a85?style=flat-square&logo=vercel&logoColor=white" height="22" alt="Vercel">
    </td>
  </tr>
  <tr>
    <th align="left">Database</th>
    <td>
      <img src="https://img.shields.io/badge/MySQL-4a6a85?style=flat-square&logo=mysql&logoColor=white" height="22" alt="MySQL">
      <img src="https://img.shields.io/badge/PostgreSQL-4a6a85?style=flat-square&logo=postgresql&logoColor=white" height="22" alt="PostgreSQL">
    </td>
  </tr>
  <tr>
    <th align="left">AI &amp; Graphics</th>
    <td>
      <img src="https://img.shields.io/badge/PyTorch-4a6a85?style=flat-square&logo=pytorch&logoColor=white" height="22" alt="PyTorch">
      <img src="https://img.shields.io/badge/OpenCV-4a6a85?style=flat-square&logo=opencv&logoColor=white" height="22" alt="OpenCV">
      <img src="https://img.shields.io/badge/OpenGL-4a6a85?style=flat-square&logo=opengl&logoColor=white" height="22" alt="OpenGL">
      <img src="https://img.shields.io/badge/GLSL-4a6a85?style=flat-square&logo=opengl&logoColor=white" height="22" alt="GLSL">
      <img src="https://img.shields.io/badge/CUDA-4a6a85?style=flat-square&logo=nvidia&logoColor=white" height="22" alt="CUDA">
    </td>
  </tr>
  <tr>
    <th align="left">Tools</th>
    <td>
      <img src="https://img.shields.io/badge/Git-1b3048?style=flat-square&logo=git&logoColor=white" height="22" alt="Git">
      <img src="https://img.shields.io/badge/Docker-1b3048?style=flat-square&logo=docker&logoColor=white" height="22" alt="Docker">
      <img src="https://img.shields.io/badge/Linux-1b3048?style=flat-square&logo=linux&logoColor=white" height="22" alt="Linux">
    </td>
  </tr>
</table>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/footer-dawn.svg"><img src="https://raw.githubusercontent.com/yukinokawa/yukinokawa/main/assets/footer.svg" width="100%" alt="눈 내리는 강가"></picture>
</p>
