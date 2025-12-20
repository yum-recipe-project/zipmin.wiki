### 1. 빌드 서버 Docker 설치 (Ubuntu)

패키지 목록을 업데이트하고 필수 패키지를 설치합니다.

```
sudo apt update
```

```
sudo apt upgrade -y
```

```
sudo apt install -y \
  build-essential \
  apt-transport-https \
  ca-certificates \
  curl \
  software-properties-common 
```

자동 설치 스크립트를 사용하여 Docker를 설치합니다.

```
sudo wget -qO- https://get.docker.com/ | sh
```

Docker 서비스를 시작하고 자동 시작을 활성화합니다.

```
sudo systemctl start docker
```

```
sudo systemctl enable docker
```

sudo 없이 docker 명령어를 사용하기 위해 현재 사용자를 Docker 그룹에 추가합니다.

```
sudo usermod -aG docker ${USER}
```

```
sudo systemctl restart docker
```

Docker 설치를 확인합니다. 정상적으로 설치되었다면 Docker 버전 정보가 출력됩니다.

```
docker -v
```

<br/><br/><br/>

### 2. 배포 서버 Docker 설치 (Amazon Linux 2)

루트 권한으로 이동하여 패키지를 업데이트 합니다.

```
sudo yum update -y
```

Docker를 설치합니다.

```
sudo yum install docker -y
```

Docker 서비스를 시작하고 자동 시작을 활성화합니다.

```
sudo systemctl start docker
```

```
sudo systemctl enable docker
```

sudo 없이 docker 명령어를 사용하기 위해 현재 사용자를 Docker 그룹에 추가합니다.

```
sudo usermod -aG docker ec2-user
```

```
sudo systemctl restart docker
```

Docker 설치를 확인합니다. 정상적으로 설치되었다면 Docker 버전 정보가 출력됩니다.

```
docker -v
```