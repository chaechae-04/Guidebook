# 📘 Git & GitHub 협업 가이드

> 이 문서는 **팀 프로젝트에서 Git과 GitHub를 올바르게 사용하기 위한 기준 문서**입니다.  
> 모든 팀원은 작업 전 반드시 읽어주세요.

---

## 📋 목차
- [Git이란?](#git이란)
- [GitHub란?](#github란)
- [Git 기본 개념](#git-기본-개념)
- [Git 기본 명령어](#git-기본-명령어)
- [GitHub 기본 사용 흐름](#github-기본-사용-흐름)
- [브랜치 전략](#브랜치-전략)
- [커밋 메시지 규칙](#커밋-메시지-규칙)
- [협업 시 주의사항](#협업-시-주의사항)
- [자주 발생하는 실수](#자주-발생하는-실수)
- [작업 전 체크리스트](#작업-전-체크리스트)

---

<a id="git이란"></a>
## 🔍 Git이란?
> **소스코드 버전 관리 도구**

- 코드 변경 이력을 관리
- 이전 상태로 되돌릴 수 있음
- 여러 사람이 동시에 작업 가능

📌 한 줄 요약  
👉 **"코드 저장 + 타임머신"**

---

<a id="github란"></a>
## 🌐 GitHub란?
> Git 저장소를 **온라인에서 관리하는 서비스**

- Git 저장소를 클라우드에 저장
- 팀원 간 코드 공유
- Pull Request를 통한 코드 리뷰

📌 관계 정리  
- Git → 도구
- GitHub → Git 저장소를 올려두는 플랫폼

---

<a id="git-기본-개념"></a>
## 🧱 Git 기본 개념

### 저장소 (Repository)
- 프로젝트 전체를 관리하는 공간

### 작업 흐름
```
Working Directory → Staging Area → Repository
```

- Working Directory: 실제 작업 중인 파일
- Staging Area: 커밋할 파일 선택
- Repository: 커밋이 저장되는 공간

---

<a id="git-기본-명령어"></a>
## ⌨️ Git 기본 명령어

### Git 초기화
```
git init
```

### 상태 확인
```
git status
```

### 파일 추가
```
git add .
```

### 커밋
```
git commit -m "커밋 메시지"
```

### 원격 저장소 연결
```
git remote add origin 저장소주소
```

### 푸시
```
git push origin main
```

### 풀
```
git pull origin main
```

---

<a id="github-기본-사용-흐름"></a>
## 🔄 GitHub 기본 사용 흐름

### 1️⃣ 저장소 클론
```
git clone 저장소주소
```

### 2️⃣ 브랜치 생성
```
git checkout -b feature/login
```

### 3️⃣ 작업 후 커밋
```
git add .
git commit -m "feat: 로그인 기능 구현"
```

### 4️⃣ 원격 브랜치 푸시
```
git push origin feature/login
```

### 5️⃣ GitHub에서 Pull Request 생성
- main 브랜치로 병합 요청
- 팀원 코드 리뷰 후 merge

---

<a id="브랜치-전략"></a>
## 🌿 브랜치 전략

### 기본 브랜치
- **main** : 배포 및 기준 브랜치
- **feature/** : 기능 개발 브랜치

### 브랜치 네이밍 규칙
```
feature/기능명
fix/버그명
refactor/리팩토링명
```

📌 예시
- feature/login
- fix/auth-error

---

<a id="커밋-메시지-규칙"></a>
## ✍️ 커밋 메시지 규칙

### 커밋 타입
- feat: 새로운 기능
- fix: 버그 수정
- refactor: 리팩토링
- docs: 문서 수정
- style: 코드 스타일 변경
- chore: 기타 작업

### 커밋 메시지 예시
```
feat: 로그인 API 구현
fix: 토큰 만료 오류 수정
docs: API 명세서 추가
```

📌 **한 커밋 = 하나의 작업**

---

<a id="협업-시-주의사항"></a>
## ⚠️ 협업 시 주의사항

❌ main 브랜치에서 직접 작업 금지  
❌ 의미 없는 커밋 메시지 금지  
❌ Pull 받지 않고 Push 금지  

✅ 작업 전 항상 pull  
✅ 기능 단위로 브랜치 생성  
✅ PR 설명 자세히 작성  

---

<a id="자주-발생하는-실수"></a>
## 💥 자주 발생하는 실수

### 1. pull 안 하고 push
→ 충돌(conflict) 발생

### 2. main에서 작업
→ 코드 꼬임 + 롤백 어려움

### 3. 커밋 안 하고 작업 누적
→ 작업 이력 관리 불가

---

<a id="작업-전-체크리스트"></a>
## ✅ 작업 전 체크리스트

- [ ] 현재 브랜치가 main인가?
- [ ] 최신 코드로 pull 했는가?
- [ ] 작업 브랜치를 새로 생성했는가?
- [ ] 커밋 메시지가 규칙에 맞는가?
- [ ] PR 설명을 작성했는가?

---

📌 **이 문서는 팀 프로젝트의 Git 사용 기준입니다.**  
📌 **규칙 위반 시 코드 리뷰에서 반려될 수 있습니다.**
