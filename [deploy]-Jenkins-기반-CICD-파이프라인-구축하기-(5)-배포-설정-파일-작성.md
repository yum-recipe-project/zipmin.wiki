### 1. Dockerfile 작성

Dockerfile 파일은 Docker Image를 생성하기 위한 스크립트 설정 파일입니다. Dockerfile은 깃허브 레포지토리 루트에 Dockerfile이라는 이름으로 있어야 합니다.

```java
FROM tomcat:10.1-jdk21-temurin

# 기존 ROOT 앱 제거
RUN rm -rf /usr/local/tomcat/webapps/ROOT

# WAR를 ROOT로 배포
ARG WAR_FILE=build/libs/zipmin.war
COPY ${WAR_FILE} /usr/local/tomcat/webapps/ROOT.war

EXPOSE 8080
```

이 Dockerfile은 **JDK 21**이 포함된 **Tomcat 10.1 이미지**를 기반으로 컨테이너를 생성합니다. 이후 기본 ROOT 애플리케이션을 제거하고 Gradle로 빌드된 WAR 파일을 ROOT.war로 배포합니다. 이를 통해 Tomcat 컨텍스트 경로 없이 애플리케이션이 바로 시작되므로 구성하며 8080 포트를 외부에 노출합니다.

<br/><br/><br/>

### 2. Jenkinsfile 작성

대표적인 Jenkins 파이프라인 구성 방식에는 Pipeline script, Git SCM, Blue Ocean이 있습니다. 여기서는 파이프라인을 코드로 관리하기 위해 Git SCM 방식을 사용합니다. Git SCM 방식은 Git에 Jenkinsfile을 생성하고 빌드 시작 시 파이프라인 프로젝트에서 호출을 실행합니다.

Jenkinsfile 파일은 Jenkins 파이프라인의 정의를 포함하고 있는 텍스트 파일입니다. Jenkinsfile 파일은 깃허브 레포지토리 루트에 Jenkinsfile이라는 이름으로 있어야 합니다. Jenkins Pipline Job이 이 파일을 읽어서 stage들을 실행합니다.

#### <u>2.1 Environment</u>

```java
pipeline {
	agent any
	environment { 
		IMAGE = “yumrecipe/zipmin:latest"
		DEPLOY_HOST = “15.164.104.202“
		DEPLOY_USER = "ec2-user"
		APP_NAME = “zipmin"
	}
}
```

파이프라인에서 사용할 환경 변수들을 지정하는 디렉티브입니다. 일반적으로 다음과 같은 변수들을 지정합니다.

* **IMAGE** : DockerHub에 올릴 이미지 이름
* **DEPLOY_HOST** : 배포 서버 인스턴스 IP 주소 혹은 퍼블릭 DNS 주소
* **DEPLOY_USER** : 배포 서버 EC2에 접속할 리눅스 계정
* **APP_NAME** : 컨테이너 이름

<br/>

#### <u>Stages & Steps</u>

stage는 파이프라인의 작업 단계를 논리적으로 나눈 단위입니다. steps는 해당 stage 안에서 실제로 실행할 명령이나 작업들을 정의하는 영역입니다. 기본 형식은 다음과 같습니다.

```java
pipeline {
	agent any
	stages {
		stage('Example') {
			steps {
				echo 'Hello World'
			}
		}
	}
}
```

* **Checkout** : Jenkins 파이프라인이 실행될 때 Git 저장소의 소스 코드를 워크스페이스로 가져오는 단계입니다. 여기서는 checkout scm으로 설정하여 Jenkins Job에 미리 설정된 SCM(Git) 정보를 그대로 사용하여 코드를 체크아웃합니다.

```java
// Git 저장소에서 소스 코드 체크아웃
stage('Checkout') {
	steps {
		checkout scm
	}
}
```

* **Build WAR** : Spring 기반 프로젝트를 WAR 파일로 빌드하는 단계입니다.

```java
// WAR 파일 빌드
stage('Build WAR') {
	steps {
		sh './gradlew clean bootWar -x test’
	}
}
```

* **Build Docker Image** : Git 저장소에 있는 Dockerfile을 사용해 Docker 이미지를 생성하는 단계입니다.

```java
// Dockerfile을 기반으로 이미지 빌드
stage('Build Docker Image') {
	steps {
		sh "docker build -t ${IMAGE} .”
	}
}
```

* **Push to Docker Hub** : 빌드된 Docker 이미지를 DockerHub 레지스트리에 업로드하는 단계입니다.

```java
// DockerHub에 이미지 Push
stage('Push to Docker Hub') {
	steps {
		// Jenkins Credentials에 저장된 계정과 토큰을 환경 변수로 주입
		withCredentials([usernamePassword(
			credentialsId: ‘docker-hub’,
			usernameVariable: ‘DOCKERHUB_USERNAME’,
			passwordVariable: ‘DOCKERHUB_PASS’
		)]) {
			// DockerHub 로그인 후 이미지 push하고 로그아웃
			sh “””
				echo “${DOCKERHUB_PASS}” | docker login -u \
					“${DOCKERHUB_USERNAME}” —password-stdin
				docker push ${IMAGE}
				docker logout
			“””
		}
	}
}
```

* **Deploy on Project Server** : 배포 서버에서 최신 이미지를 pull 받아 컨테이너를 재기동하는 단계입니다.

```java
// 배포 서버에서 최신 이미지로 컨테이너 재배포
stage('Deploy on Project Server') {
	steps {
		// 배포에 필요한 민감 정보를 환경 변수로 주입
		withCredentials([
			string(credentialsId: ‘DATABASE_USERNAME',
				variable: ‘DATABASE_USERNAME'),
			string(credentialsId: ‘DATABASE_PASSWORD',
				variable: ‘DATABASE_PASSWORD'),
			string(credentialsId: 'JWT_SECRET', variable: ‘JWT_SECRET'),
			string(credentialsId: ‘GOOGLE_CLIENT_ID',
				variable: ‘GOOGLE_CLIENT_ID'),
			string(credentialsId: ‘GOOGLE_CLIENT_SECRET',
				variable: 'GOOGLE_CLIENT_SECRET'),

			string(credentialsId: ‘NAVER_CLIENT_ID',
				variable: ‘NAVER_CLIENT_ID'),
			string(credentialsId: ‘NAVER_CLIENT_SECRET',
				variable: ‘NAVER_CLIENT_SECRET'),
			string(credentialsId: ‘MAIL_USERNAME’,variable: ‘MAIL_USERNAME'),
			string(credentialsId: ‘MAIL_PASSWORD’, variable: 'MAIL_PASSWORD')
		]) {
			// 배포 서버 접속 권한을 부여 후 컨테이너 실행
			sshagent(credentials: ['zipmin-ssh']) {
				sh “""
					ssh -o StrictHostKeyChecking=no \
						${DEPLOY_USER}@${DEPLOY_HOST} '
						set -e
						umask 077
						cat > /home/ec2-user/zipmin.env <<-EOF
							DATABASE_USERNAME=${DATABASE_USERNAME}
							DATABASE_PASSWORD=${DATABASE_PASSWORD}
							JWT_SECRET=${JWT_SECRET}
							GOOGLE_CLIENT_ID=${GOOGLE_CLIENT_ID}
							GOOGLE_CLIENT_SECRET=${GOOGLE_CLIENT_SECRET}
							NAVER_CLIENT_ID=${NAVER_CLIENT_ID}
							NAVER_CLIENT_SECRET=${NAVER_CLIENT_SECRET}
							MAIL_USERNAME=${MAIL_USERNAME}
							MAIL_PASSWORD=${MAIL_PASSWORD}
						EOF
								
						docker pull ${IMAGE}
						docker rm -f ${APP_NAME} || true
						docker run -d --name ${APP_NAME} -p 8586:8080 
							\—env-file /home/ec2-user/zipmin.env ${IMAGE}
					'
				"""
			}
		}
	}
}
```

위의 코드를 사용할 때 EOF 시작과 끝 사이에 탭을 제외하고 어떤 문자도 들어가지 않도록 주의해야 합니다.


<br/><br/><br/>

### 3. docker-compose.yml 작성

Docker Compose란 복수의 컨테이너를 정의하고 실행하기 위한 도구입니다. 여러 개의 docker build와 docker run 명령어들을 하나의 Configuration 파일에 넣고 간단한 명령어들로 이를 제어가 가능합니다.

빌드 서버의 아래 경로에 docker-compose.yml 파일을 작성했습니다.

```
cd ~/jenkins
```

```
vi docker-compose.yml
```

파일의 내용은 다음과 같이 작성합니다. 이는 빌드 서버 인스턴스의 종류와 jenkins 컨테이너 구성 방식에 따라 달라질 수 있습니다.

```java
version: '3'

services:
	jenkins:
		image: jenkins/jenkins:lts
		container_name: jenkins
		user: root
		ports:
			- “8081:8080"
			- “50000:50000"
		volumes:
			- jenkins_home:/var/jenkins_home
			- /var/run/docker.sock:/var/run/docker.sock

volumes:
	jenkins_home:
```

* **version** : Compose 파일 버전
* **services** : 실행할 컨테이너 목록
* **build** : Dockerfile 경로
* **image** : 사용할 이미지
* **ports** : 포트 매핑 (호스트:컨테이너)
* **jenkins_home 볼륨** : 잡과 플러그인과 설정이 컨테이너가 교체되더라도 유지됨
* **docker.sock 마운트** : Jenkins 컨테이너에서 호스트 Docker를 제어 (DooD)

이후 아래 명령어를 통해 Jenkins 컨테이너를 생성하고 실행할 수 있습니다.

```
docker compose up -d
```

<br/><br/><br/>

### 4. build.gradle

여기서는 WAR 파일로 배포할 것이므로 아래 내용을 build.gradle 파일에 추가합니다.

```gradle
// WAR 빌드
bootWar {
    archiveFileName = 'zipmin.war'
}

war {
    enabled = false
}
```