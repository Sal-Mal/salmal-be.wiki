# CD 설정 및 AWS 인프라 구축하기



## [STEP 1] AWS 에 S3 버킷에 프로젝트 빌드 파일 올리기

### 1. IAM 생성

- `S3` 접근 권한 부여
- `CodeDeploy` 접근 권한 부여

### 2. S3 버킷 생성

- `public ip access` 비활성화
- `secret-key` 생성

### 3. GitHub Action Secret 등록

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/98879930-aaaf-48d0-a1db-0fb4944b0d6e)

다음과 같은 과정으로 이루어진다.

1. 다른 레포에 있는 서브모듈 가져오기
2. JDK 11 설치
3. Gradle 캐싱 (속도 증가를 위해)
4. 권한 부여 및 프로젝트 빌드
5. 결과물 압축
6. AWS 인증
7. S3 업로드

### 4. Github Action Flow 정의

```yml
name: deploy

on:
  push:
    branches:
      - main

env:
  S3_BUCKET_NAME: salmal-s3
  PROJECT_NAME: salmal

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: 체크아웃
        uses: actions/checkout@v3

      - name: 서브모듈 레파지토리 가져오기
        uses: actions/checkout@v3
        with:
          token: ${{ secrets.SUBMODULE_TOKEN }}
          submodules: recursive

      - name: JDK 11 설치
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Gradle 캐싱
        uses: actions/cache@v3
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-    

      - name: Gradle 명령 실행을 위한 권한을 부여
        run: chmod +x gradlew

      - name: Gradle 빌드
        uses: gradle/gradle-build-action@bd5760595778326ba7f1441bcf7e88b49de61a25 # v2.6.0
        with:
          arguments: build

      - name: Make zip file (zip 으로 압축)
        run: zip -r ./$GITHUB_SHA.zip .
        shell: bash

      - name: Configure AWS credentials (AWS 인증 설정)
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}

      - name: Upload to S3 (S3에 업로드)
        run: aws s3 cp --region ${{ secrets.AWS_REGION }} ./$GITHUB_SHA.zip s3://$S3_BUCKET_NAME/$PROJECT_NAME/$GITHUB_SHA.zip

#      - name: CodeDeploy (CodeDeploy를 통해 EC2에 전달)
#        run: aws deploy create-deployment --application-name trilo-system-deploy --deployment-config-name CodeDeployDefault.AllAtOnce --deployment-group-name develop --s3-location bucket=$S3_BUCKET_NAME,bundleType=zip,key=$PROJECT_NAME/$GITHUB_SHA.zip

```

결과물을 보면 다음과 같이 S3 버킷 저장소에 프로젝트 결과물이 잘 올라간 것을 확인해볼 수 있다.

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/972ef996-5968-4e24-b1ef-db0346d7a947)

## [STEP 2] Code Deploy 를 통해 S3에 저장된 프로젝트 파일을 EC2에 전달하기

### 1. EC2 생성

- Amazon Linux 2 
- pem 키 생성 후 SSH 연결

### 2. EC2 SSH 연결 후 JAVA 및 CodeDeploy 설치


JAVA 11 설치
```
sudo amazon-linux-extras install java-openjdk11
```

[CodeDeploy 설치](https://docs.aws.amazon.com/ko_kr/codedeploy/latest/userguide/codedeploy-agent-operations-install-linux.html)
```
# 패키지 매니저 업데이트, ruby 설치
sudo yum update
sudo yum install ruby
sudo yum install wget

# 서울 리전에 있는 CodeDeploy 리소스 키트 파일 다운로드
cd /home/ec2-user
wget https://aws-codedeploy-ap-northeast-2.s3.ap-northeast-2.amazonaws.com/latest/install

# 설치 파일에 실행 권한 부여
chmod +x ./install

# 설치 진행 및 Agent 상태 확인
sudo ./install auto
sudo service codedeploy-agent status
```

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/656690d2-0ee7-4d01-85c4-75fcbea82fcb)

만약 실행중이 아니라면 다음의 커멘드로 codedeploy 실행시켜야한다.

```
sudo service codedeploy-agent start
```

### 3. EC2에 IAM 역할 부여하기

> EC2 에서 `S3, CodeDeploy` 권한을 부여받아 사용할 수 있도록 IAM 권한 사용자를 생성한다.

- 역할 만들기

아래의 권한을 가지는 `CodeDeploy-S3-Role` 이라는 이름의 `역할`을 생성한다.

![image](https://github.com/Sal-Mal/salmal-be/assets/53935439/d7b79bd3-3b70-4fb7-8976-3aa82111b467)


- 역할 부여하기

### 4. CodeDeploy 어플리케이션 생성



## [STEP 3] Nginx 설정 및 무중단 배포 설정하기

> 본래는 로드밸런서의 역할을 하기에 별도의 EC2로 분리하는 것이 맞다. 하지만 지금 당장은 프리티어 계정의 여유분이 없고 그렇다고 AWS 로드밸런서를 도입하기엔 (당장 서버도 한개여서 분산환경 구축할 이유도 없고..) 시간이 너무 짧으며 `빠르게 배포환경을 구축하여 IOS 분들과의 원활한 협업을 진행하기 위해서` ONLY 한 개의 서버에 몽땅 때려박는다. `시간이 남으면 서버 다중화와 DB 다중화, 그리고 제대로된 로드밸런서 및 스케줄링을 설정하여 더 많은 트래픽을 수용할 수 있는 서비스 환경을 구축하기로 한다`.




## 참고자료

- https://hyunki99.tistory.com/94
- https://wbluke.tistory.com/39