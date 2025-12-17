## 1. 스왑 메모리 할당

루트 파일 시스템에 스왑 파일을 생성합니다. 명령에서 bs는 블록 크기이고 count는 블록 수입니다. 스왑 파일의 크기는 dd 명령의 블록 크기 옵션에 count 옵션을 곱한 값입니다. 이 값을 조정하여 원하는 스왑 파일 크기를 결정합니다.

```
sudo dd if=/dev/zero of=/swapfile bs=128M count=32
```

스왑 파일의 읽기 및 쓰기 권한을 업데이트 합니다.

```
sudo chmod 600 /swapfile
```

Linux 스왑 영역을 설정합니다.

```
sudo mkswap /swapfile
```

스왑 공간에 스왑 파일을 추가하여 스왑 파일을 즉시 사용할 수 있도록 합니다.

```
sudo swapon /swapfile
```

절차가 성공적으로 완료되었는지 확인합니다.

```
sudo swapon -s
```

부팅 시 스왑 파일을 시작하도록 설정하기 위해 편집기에서 파일을 엽니다.

```
sudo vi /etc/fstab
```

파일 끝에 다음 새 줄을 추가하고 파일을 저장한 다음 종료합니다.

```
/swapfile swap swap defaults 0 0
```

<br/><br/><br/>

## 2. Docker로 Jenkins 설치

Jenkins를 Docker 컨테이너로 실행합니다. 앞서 EC2의 인바운드 규칙에서 8081 포트를 열어주었으므로 아래와 같이 8081로 매핑합니다.

```
sudo docker run -d -p 8081:8080 -p 50000:50000 -v /jenkins:/var/jenkins -v /home/ubuntu/.ssh:/root/.ssh -v /var/run/docker.sock:/var/run/docker.sock --name jenkins -u root jenkins/jenkins:lts
```

LTS 버전의 Jenkins 이미지 파일을 내려받습니다.

```
docker pull jenkins/jenkins:lts
```

내려 받아진 이미지를 확인합니다.

```
docker images
```

Jenkins 이미지를 컨테이너로 실행합니다.

```
docker start jenkins
```

아래 명령어로 실행 중인 컨테이너를 확인합니다.

```
sudo docker ps
```

<br/><br/><br/>

## 3. Jenkins 접속 후 계정 설정하기

AWS EC2 인스턴스에서 퍼블릭 IPv4 주소를 확인할 수 있습니다. 해당 `퍼블릭-IPv4-주소:8081` 로 접속합니다. 만약 시간이 오래 걸리면 인바운드 규칙이 제대로 설정되어 있는지 확인해야 합니다.

<img width="650" src="https://github.com/user-attachments/assets/90b5b60c-5963-4fb4-a505-d9d48409e118" />


위의 Administrator password 에 입력할 초기 패스워드는 다음 명령어로 확인할 수 있습니다.

```
docker logs jenkins
```

다음으로 플러그인 설치를 진행하는데 디폴트 설정인 Install suggested plugins을 선택하여 설치를 진행합니다.

설치가 완료되면 Admin User의 Username과 Password를 설정할 수 있습니다. 앞으로 접속할 때 해당 계정으로 로그인하기 때문에 기억하고 있어야 합니다.

<br/><br/><br/>

## 3. GitHub WebHook 연동

### 3.1 GitHub에서 설정

1. 깃허브 레포지토리에서 Settings > Webhooks > Add webhooks 를 선택합니다.

2. Payload URL을 http://{Jenkins 서버 접속 URL}/github-webhook/ 의 형식으로 입력한 후 Add webhook 을 선택합니다.

<img width="650" src="https://github.com/user-attachments/assets/db74703a-7f64-41dc-8ab8-77ce7e2437bd" />

<br/><br/>

### 3.2 Jenkins에서 Job 설정

1. Jenkins 대시보드의 Jenkins 관리 > Available plugins 에서 Github Integration 플러그인을 설치합니다.

<img width="650" src="https://github.com/user-attachments/assets/a7b59314-a48f-4087-9646-37505845b2eb" />

2. Jenkins 대시보드에서 새로운 Item > Pipline > OK 를 선택합니다.

<img width="650" src="https://github.com/user-attachments/assets/df2816f7-87c2-4d47-a02e-cbe71208a83b" />

3. GitHub project 를 선택하고 깃허브 레포지토리 주소를 입력합니다.

<img width="650" src="https://github.com/user-attachments/assets/593750f5-75f5-4f6a-9356-0aa568f58e4c" />

4. Triggers는 GitHub hook trigger for GITScm polling 을 선택합니다.

<img width="650" src="https://github.com/user-attachments/assets/b37f988e-6e05-4a9f-ad3c-8d3503345413" />

5. Definition은 Pipeline script from SCM 으로 선택합니다. 이렇게 해야 깃허브 레포지토리에 있는 Jenkinsfile을 읽어서 파이프라인 작업을 수행할 수 있습니다. 또한 Repository URL에는 레포지토리 주소를 입력하고 public 레포지토리인 경우 Credential을 none으로 지정합니다. 마지막으로 Branch Specifier는 변경사항이 push될 브랜치를 설정합니다.

<img width="650" src="https://github.com/user-attachments/assets/c556f9eb-d2b4-4e75-b647-b9e2fece4e8c" />

<br/><br/><br/>

## Jenkins와 배포 서버 연동


