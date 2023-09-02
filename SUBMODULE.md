# 🛠 서브 모듈

## 📌 도입 이유

AWS 계정 정보, DB 계정 정보, JWT 관련 정보 등 애플리케이션에 필요한 모든 정보들이 `설정 파일`에 담기게 된다.
이러한 `민감한 정보들이 담겨있는 설정 파일은 Github 저장소에 그대로 올라가게 되면 안된다`. 즉, 적절한 암호화 과정이 필요하다.

설정 파일이 노출이 안되게 하는 방법은 여러가지가 있다. 

### 1. gitignore 처리 및 수작업으로 서버에 올리기
너무 재래식 방법이고, 버전 관리가 안됨. 무엇보다 그 과정이 수작업이라 너무너무 귀찮아서 반려
### 2. Jasypt 암호화
암호화를 위한 별도의 라이브러리 의존성을 추가하고 코드도 추가해야하는데 단순히 `암호화`를 위해서 별도의 작업을 실행해주어야 한다. 너무 귀찮고 과해서 반려 
### 3. GitHub Secret
매번 이력이 바뀔 때마다 GitHub Secret 에 등록하는 수고스러움을 견디기 싫음 + 버전 관리가 안되어서 반려
### 4. SubModule 
채택..!
 
## 📌 적용 방법

### 1. private 저장소 생성

### 2. 서브 모듈 연동

```
git submodule add [서브모듈 URL] [폴더 생성 위치]
```
![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/c3ecce89-44e3-4a56-9066-f5d24da5fd1b)

아래와 같은 `.gitmodules` 파일이 생성된다.

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/dd24f6e2-0019-4d9a-8d98-49eebef9a619)

## 📌 관리

### 서브 모듈 포함 clone 하기
 
```
$ git clone --recurse-submodules https://github.com/devHudi/super-repository.git
```

### 서브 최신 커밋 내역 가져오기

```
$ git submodule update --remote
```