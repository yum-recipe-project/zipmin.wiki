### 1. 스왑 메모리 할당

Jenkins는 빌드 과정에서 메모리를 비교적 많이 사용하므로 프리티어 인스턴스에서는 스왑 메모리 설정이 필요합니다. 루트 파일 시스템에 4GB 크기의 스왑 파일을 생성합니다. 약간의 지연이 발생할 수 있습니다.

```
sudo dd if=/dev/zero of=/swapfile bs=128M count=32
```

스왑 파일의 읽기 및 쓰기 권한을 업데이트 합니다.

```
sudo chmod 600 /swapfile
```

스왑 영역을 생성하고 활성화합니다.

```
sudo mkswap /swapfile
```

```
sudo swapon /swapfile
```

스왑 파일이 성공적으로 활성화 되었는지 확인합니다.
```
sudo swapon -s
```

부팅 시 스왑 파일을 자동 시작하도록 설정하기 위해 편집기에서 파일을 엽니다.

```
sudo vi /etc/fstab
```

파일의 마지막 줄에 아래 내용을 추가하고 저장합니다.

```
/swapfile swap swap defaults 0 0
```

<br/><br/><br/>

### 2. Docker로 Jenkins 설치

Jenkins를 Docker 컨테이너로 실행합니다. 앞서 EC2 보안 그룹에서 **8081 포트**를 개방했으므로 Jenkins 포트는 아래와 같이 8081로 매핑합니다.

```
sudo docker run -d \
	-p 8081:8080 \
	-p 50000:50000 \
	-v /jenkins_home:/var/jenkins_home \
	-v /var/run/docker.sock:/var/run/docker.sock \
	--name jenkins \
	-u root \
	jenkins/jenkins:lts
```

LTS 버전의 Jenkins 이미지 파일을 내려받습니다.

```
docker pull jenkins/jenkins:lts
```

Jenkins 이미지를 컨테이너로 실행합니다.

```
docker start jenkins
```

아래 명령어로 실행 중인 컨테이너를 확인합니다.

```
docker ps
```

<br/><br/><br/>

### 3. Jenkins 계정 설정

빌드 서버의 AWS EC2 인스턴스에서 퍼블릭 IPv4 주소를 확인할 수 있습니다. 해당 `퍼블릭-IPv4-주소:8081`로 접속합니다. 만약 시간이 오래 걸리면 인바운드 규칙이 제대로 설정되어 있는지 확인해야 합니다.

![image](https://github.com/user-attachments/assets/6f36f94b-dc21-4ff4-bffa-daa959948c48)

<br/>

위의 **Administrator password**에 입력할 초기 패스워드는 다음 명령어로 확인할 수 있습니다.

```
docker logs jenkins
```

이후 **Install suggested plugins**를 선택하여 플러그인 설치를 진행합니다. 설치가 완료되면 관리자 계정을 생성합니다. 해당 계정은 이후 Jenkins 접속 시 사용되므로 반드시 기억해 두어야 합니다.

<br/><br/><br/>

### 4. Jenkins와 GitHub 연동

#### <u>4.1 GitHub Webhook 설정</u>

깃허브 레포지토리에서 **Settings > Webhooks > Add webhooks**를 선택합니다.

![image](https://github.com/user-attachments/assets/9874fd43-9346-4e9a-9d1c-e038d195d3e9)

<br/>

Payload URL을 `http://Jenkins-서버-URL/github-webhook/`의 형식으로 입력한 후 **Add webhook**을 선택합니다.

![image](https://github.com/user-attachments/assets/e63a9c1b-0a7b-4a7d-8ee6-d1112581a512)

<br/>

#### <u>4.2 Jenkins Job 설정</u>

Jenkins 대시보드의 **Jenkins 관리 > Plugins > Available plugins에서 GitHub Integration** 플러그인을 설치합니다.

![image](https://github.com/user-attachments/assets/06e8916c-87c0-46ac-a527-2111051c2abe)

<br/>

Jenkins 대시보드에서 새로운 **Item > Pipline > OK**를 선택합니다.

![image](https://github.com/user-attachments/assets/d51cb528-49ec-405b-9fce-52800b7cc5ec)

<br/>

**GitHub project**를 선택하고 깃허브 레포지토리 주소를 입력합니다.

![image](https://github.com/user-attachments/assets/37a3f1be-93a2-467a-83b9-0dd2c487547f)

<br/>

Triggers는 **GitHub hook trigger for GITScm polling**을 선택합니다.

![image](https://github.com/user-attachments/assets/a6979731-6fdb-4aea-8af5-d7af628be4d4)

<br/>

다음과 같이 Definition을 설정합니다.

![image](https://github.com/user-attachments/assets/8aa1047a-f3d7-41b6-87f2-2e73dea49c76)

* **Definition** : Pipeline script from SCM
* **SCM** : Git
* **Repository URL** : 연결할 레포지토리 주소 입력
* **Credentials** : 퍼블릭 레포지토리인 경우 none
* **Branch Sepecifier** : 배포 대상 브랜치 설정

<br/><br/><br/>

### 5. Jenkins와 배포 서버 연동 (SSH)

#### <u>5.1 SSH Agent 플러그인 설치</u>

Jenkins의 대시보드에서 **Jenkins 관리 > Plugins > Available plugins**에서 **SSH Agent 플러그인**을 설치합니다.

![image](https://github.com/user-attachments/assets/725550ba-0c4e-4cf8-8b37-d18c3c932ed6)

<br/>

#### <u>5.2 Jenkins Credentials 등록</u>

Jenkins 대시보드에서 **Jenkins 관리 > Credentials**를 선택합니다.

![image](https://github.com/user-attachments/assets/a9c9d305-f460-4ff2-89f6-3c086d909d18)

<br/>

Domains 항목에서 **(global)**을 선택해 **Global credentials (unrestricted)**로 이동합니다.

![image](https://github.com/user-attachments/assets/3c478d21-dfa6-4dfc-90c5-60db1662e62a)

<br/>

**Add Credentials**를 누르고 다음과 같이 내용을 입력해 Credentials를 등록합니다.

![image](https://github.com/user-attachments/assets/6013f0eb-3991-4f2a-95a0-736a0066dfbf)

* **Kind** : SSH Username with private key
* **Scope** : Global
* **ID** : zipmin-ssh (← Pipeline Script 작성 시 credentialsId로 사용 예정)
* **Username** : ec2-user (← 본인 EC2의 username 확인 후 입력 필요)
* **Primary Key** : Enter directly 후 pem 입력 (←BEGIN과 END 줄도 함께 입력 필요)
