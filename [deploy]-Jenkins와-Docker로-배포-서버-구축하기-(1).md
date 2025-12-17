### 서비스 아키텍처

GitHub 저장소에 변경 사항이 생기면 Jenkins가 자동으로 실행되어 Docker 이미지를 빌드하고 DockerHub에 업로드합니다. 이후 Jenkins는 프로젝트 EC2 서버에서 최신 이미지를 Pull 하여 기존 컨테이너를 교체하고 변경된 애플리케이션을 즉시 실행합니다.

<img src="https://github.com/user-attachments/assets/e180ff9c-239e-44bf-8bab-1672ba900edd" />

<br/><br/>

### 빌드 서버 인스턴스 생성

다음과 같이 Jenkins를 설치할 배포 서버의 인스턴스를 생성합니다.

* **이름** : Zipmin Jenkins 서버
* **AMI** : Amazon Linux 2
* **아키텍처** : 64비트(x86)
* **인스턴스 유형** : t3.micro
* **키 페어** : 새 키 페어 생성함 zipmin-jenkins.pem
* **스토리지** : 30기가

<br/><br/>

### 보안 그룹


<br/><br/>

### EC2에 Docker 설치

1. 루트 권한으로 이동하여 패키지를 업데이트합니다.

```
sudo yum update -y
```

2. Docker를 설치합니다.

```
sudo yum install docker -y
```

3. Docker 서비스를 시작하고 자동 시작을 활성화합니다.

```
sudo systemctl start docker
sudo systemctl enable docker
```

4. sudo 명령어 없이 Docker 명령어를 사용하기 위한 설정을 합니다.

```
sudo usermod -aG docker ec2-user
```
