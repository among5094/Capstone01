#  🖥️ 2024년 졸업작품 캡스톤


### 🐶 과제명
- 윗펫(with pet) - 반려인 간 소통과 정보 공유를 위한 커뮤니티 플랫폼

<br>

### 💡 프로젝트 기획 배경
- 1인 가구의 증가와 함께 반려동물을 가족처럼 여기는 사람들이 늘어나면서 반려동물 양육에 관한 정보를 공유하고, 공통의 관심사를 가진 반려인들이 소통할 수 있는 공간의 필요성도 커지고 있습니다
- WithPet은 이러한 사회적 변화에 주목하여 반려동물 보호자들이 자신의 경험과 정보를 공유하고 서로 소통할 수 있도록 기획한 커뮤니티 애플리케이션입니다
- 기존 SNS와의 차별점을 만들기 위해 **객체 탐지 인공지능을 활용하여 사용자가 선택한 사진에 반려동물이 포함되어 있는지 판단하는 기능**을 개발했습니다
- 반려동물과 관련된 콘텐츠를 중심으로 커뮤니티를 구성하는 것을 목표로 했습니다

<br>

## 📱 Main Features

### 1. 회원가입 및 로그인

- Firebase Authentication 기반 사용자 인증
- 이메일 및 비밀번호를 이용한 회원가입과 로그인
- 사용자 정보 등록 및 관리
- Firebase Realtime Database 연동

### 2. 반려동물 정보 등록

- 반려동물 이름 등록
- 반려동물 종류 및 성별 선택
- 생년월일 또는 분양일 등록
- 반려동물 특이사항 관리

### 3. 커뮤니티 기능

- 게시물 제목, 내용 및 이미지 작성
- Firebase Realtime Database를 활용한 게시물 저장
- RecyclerView를 활용한 커뮤니티 피드 구현
- 사용자 프로필 조회 및 수정
- Firebase Storage를 활용한 이미지 저장

### 4. AI 기반 반려동물 객체 탐지

- YOLOv5s 기반 객체 탐지 모델 개발
- 총 6종의 반려동물 탐지
- TensorFlow Lite를 활용한 Android 환경 내 모델 추론
- 사진 선택 시 반려동물 종류 및 탐지 결과 안내
- 탐지 신뢰도가 기준에 미치지 못할 경우 다른 사진 선택 안내
<br>

## 🎬 Application Demo


### 1. WithPet 애플리케이션 전체 실행 영상

- 회원가입, 로그인, 게시물 작성, AI 기반 반려동물 객체 탐지,
사용자 프로필 등 애플리케이션의 주요 기능을 시연합니다.

[▶️ WithPet 애플리케이션 실행 영상]
(https://github.com/among5094/Capstone01/issues/1#issue-2471535983)

<br><br>
  
### 2. 회원가입 및 로그인


<img width="220" alt="WithPet_Login" src="https://github.com/user-attachments/assets/7ca3cef3-4178-406d-8a4d-7aeb6d3f3819" />
<img width="220" alt="KakaoTalk_20240612_173135436" src="https://github.com/user-attachments/assets/d4264341-04d1-4854-aff5-9a11d10337c9" />
<img width="220" alt="KakaoTalk_20240612_173135436_01" src="https://github.com/user-attachments/assets/a9f74c0e-c2c5-4939-8957-fc9b102f9721" />
<br>
<img width="220" alt="KakaoTalk_20240612_173135436_02" src="https://github.com/user-attachments/assets/268ec37e-dd3f-4d03-840b-816268cf1027" />
<img width="220" alt="KakaoTalk_20240612_173135436_03" src="https://github.com/user-attachments/assets/d49a045f-124a-4ac8-858d-15f17823045b" />
<img width="220" alt="KakaoTalk_20240612_173135436_04" src="https://github.com/user-attachments/assets/bd06c38a-2be3-4861-bab8-f71e800b238f" />

<br><br>

### 3. Firebase 연동

- 회원가입 후 DB저장된 모습
  [▶️ 회원가입 후 DB 저장 영상](https://github.com/user-attachments/assets/f6b4f475-45ef-4e72-a595-6ad29a24c92f)

- 게시물 업로드 후 DB에 저장된 모습
  [▶️ 게시물 업로드 후 DB 저장 영상](https://github.com/user-attachments/assets/c0b949c7-a0df-481a-a56c-9d685c654f49)

<br><br>

### 4. AI 기반 반려동물 객체 탐지

<img width="220" alt="KakaoTalk_20240612_173135436_06" src="https://github.com/user-attachments/assets/43039613-653c-4d42-8d04-f7dce9a61495" />
<img width="220" alt="KakaoTalk_20240612_173135436_07" src="https://github.com/user-attachments/assets/faa68dab-7b76-440f-8c17-ed8d52230ec7" />
<img width="220" alt="KakaoTalk_20240612_173135436_08" src="https://github.com/user-attachments/assets/89886dc0-a34a-42d4-aee1-f7ae2cc2205e" />

<br><br>

### 5. 사용자 프로필
<img width="220" alt="KakaoTalk_20240612_173135436_05" src="https://github.com/user-attachments/assets/678624fb-a2c4-429e-ba5a-c4371c3ab756" />

<br><br>

---

## 👩🏻‍💻 팀 구성 및 역할 분담

### 인공지능(AI)
- 👩🏻‍💻 노혜민 (조장)

모델 학습에 필요한 데이터로 모델을 학습시키고 YOLOv5를 사용하여 우리 작품에 필요한 모델을 개발하였습니다.
<br>

### 프론트엔드 (Frontend)
- 👩🏻‍💻 강지우 <https://github.com/kjw2261044>  
- 👩🏻‍💻 김지혜 <https://github.com/bsy1240>

사용자 경험(UX)과 사용자 인터페이스(UI)를 고려하여 우리 앱의 레이아웃, 색상, 폰트 등을 디자인하고 설계했습니다.
<br>

### 백엔드 (Backend)
- 👨🏻‍💻 노성겸 <https://github.com/NoAnt01>

Firebase를 연동해서 데이터베이스를 관리하고 사용자 인증, 데이터 처리 등 핵심 로직을 구현했습니다.

<br>

## 🛠️ Tech Stack

| Category | Technology |
| --- | --- |
| Language | Java, Python, XML |
| Mobile Development | Android Studio, Android SDK |
| Artificial Intelligence | YOLOv5s, PyTorch |
| Mobile AI | TensorFlow Lite |
| AI Training Environment | Google Colab |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| Storage | Firebase Storage |
| Version Control | Git, GitHub |



# 📅 개발 일정

- 4개월 전체적인 개발 일정입니다.
- 매주 월요일 5시에 모여서 약 2시간 정도 회의를 진행하였습니다.
  
<img width="519" alt="image" src="https://github.com/among5094/Capstone01/assets/106166621/a3281e7f-8640-44ab-a04a-56da835b6549">

<br>   

# 📝 다이어그램

<h3> 패키지 다이어그램</h3>

![캡스톤_패키지다이어그램](https://github.com/among5094/Capstone01/assets/106166621/5983262b-a031-4c96-b3a2-c145c7df3417)

<br>

<h3> 클래스 다이어그램</h3>

![캡디_클래스다이어그램](https://github.com/among5094/Capstone01/assets/106166621/0bb4f32b-d19a-410c-be1f-79f5681eb12a)




<br><br>







