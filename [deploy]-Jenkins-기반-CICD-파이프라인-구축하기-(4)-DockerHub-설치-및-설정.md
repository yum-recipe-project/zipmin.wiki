### 1 DockerHub 계정 및 레포지토리 생성

DockerHub에 회원가입 후 로그인 한 후 **My Hub > Create a repository**를 선택합니다.

![image](https://github.com/user-attachments/assets/985cf135-aeb9-45d6-952c-9db8e1203e02)

<br/>

**Repository Name**을 입력하고 **Create**를 선택합니다.

![image](https://github.com/user-attachments/assets/ef0da226-df94-414a-87e6-211eafd4137e)

이후 `사용자명/레포지토리명` 형태의 Docker 이미지 저장소가 생성되며 이는 CI/CD 과정에서 Docker 이미지를 관리하는 저장소로 활용됩니다.

<br/><br/><br/>

### 2. DockerHub와 GitHub 연동

#### <u>2.1 DockerHub Access Token 생성</u>

DockerHub에 로그인 후 **My Hub > Repositories > 프로필 > Account Settings**를 선택합니다.

![image](https://github.com/user-attachments/assets/aed7e87b-c292-40a3-b7d1-f72162e5dd6a)

<br/>

이후 **Personal access tokens > Generate new token**을 선택합니다.

![image](https://github.com/user-attachments/assets/76a72c93-f476-4bfc-b5a6-2cb218daad4c)

<br/>

다음과 같이 내용을 작성한 후 **Generate** 를 선택합니다. 발급된 토큰은 생성 지점에만 확인 가능하므로 반드시 안전한 곳에 기록해 두어야 합니다.

![image](https://github.com/user-attachments/assets/4ebfe4ac-0e55-45fa-8931-6756836beadb)

<br/>

#### <u>2.2 GitHub Repository에 DockerHub 정보 등록</u>

GitHub Repository에서 **Settings > Secret and variables > Actions**로 이동합니다.

![image](https://github.com/user-attachments/assets/3bf60fed-a62c-4735-9cfd-defdaada2746)

<br/>

다음과 같이 DockerHub의 아이디와 토큰을 등록합니다.

![image](https://github.com/user-attachments/assets/4ed2f897-e73e-4e31-b8d4-5c9beaa0ec7d)

<br/><br/><br/>

### 3 DockerHub와 Jenkins 연동

#### <u>3.1 DockerHub 플러그인 설치하기</u>

Jenkins 대시보드에서 **Jenkins 관리 > Plugins > Available plugins**를 선택하고 **Docker**와 **Docker Pipline** 플러그인을 설치하고 재실행합니다.

![image](https://github.com/user-attachments/assets/2a698147-d0c0-4e53-b883-cf36aa3174f9)

<br/>

#### <u>3.2 DockerHub Credentials 등록하기</u>

Jenkins 대시보드에서 Jenkins 관리 > Credentials 를 선택합니다.

![image](https://github.com/user-attachments/assets/36eeb68e-bd33-40ae-85a7-5645df1ab536)

<br/>

Domains 항목에서 **global**을 선택해 **Global credentials**로 이동합니다.

![image](https://github.com/user-attachments/assets/02349438-6262-495d-9a1d-65c6885c8699)

<br/>

다음과 같이 Credentials를 등록합니다.

![image](https://github.com/user-attachments/assets/93740f93-da3e-4afe-9294-c4c64a300043)

* **Kind** : Username with password
* **Username** : DockerHub ID
* **Password** : DockerHub Password
* **ID** : docker-hub (← Pipeline Script 작성 시 credentialsId로 사용 예정)

<br/>

#### <u>3.3Jenkins Container 내부에 Docker 설치</u>

EC2 호스트에서 Docker 컨테이너에 루트 권한으로 접속합니다.

```
sudo docker exec -u root -it jenkins bash
```

컨테이너 내부에는 기본 유틸리티가 없을 수 있으므로 Docker 설치에 필요한 패키지를 먼저 설치합니다.

```
apt update
```

```
apt install -y sudo vim wget
```

공식 자동 설치 스크립트를 사용하여 Docker를 설치합니다.

```
wget -qO- https://get.docker.com/ | sh
```

sudo 없이 Docker 명령어를 사용할 수 있도록 현재 사용자를 Docker 그룹에 추가합니다.

```
usermod -aG docker ${USER}
```

Docker 설치를 확인합니다. 정상적으로 설치되었다면 Docker 버전 정보가 출력됩니다.

```
docker -v
```