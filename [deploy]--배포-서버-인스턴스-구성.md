### 1. 배포 서버 인스턴스 생성

배포 서버의 인스턴스를 생성합니다. 이름 및 태그는 원하는 이름으로 작성합니다.

![image](https://github.com/user-attachments/assets/6939581e-b300-4cd9-8bf9-0227f89578ae)

<br/>

애플리케이션 및 OS 이미지에서 Amazon Linux 2를 선택하기 위해 **더 많은 AMI 찾아보기 > 커뮤니티 AMI**를 선택하여 `amzn2-ami-hvm` 을 검색합니다. 검색 결과에는 여러 개의 AMI가 뜨지만 다음 조건을 만족해야 공식 Amazon Linux2 입니다.

* **소유자 ID** : 137112412989 (Amazon 공식 계정)
* **AMI의 이름 패턴** : amzn2-ami-hvm-2.0.<날짜>.<빌드번호>-x86_64-gp2

이 조건을 만족하는 Amazon Linux 2 AMI는 다음과 같습니다.

![image](https://github.com/user-attachments/assets/2f7e842d-ac73-4fdf-9ee0-ce0fcbbad29a)

<br/>

인스턴스 유형은 프리티어를 지원하는 **t2.small**을 선택합니다.

![image](https://github.com/user-attachments/assets/486686e0-a968-4e74-9f21-80fcbf4b81ec)


<br/><br/><br/>

### 2. 배포 서버 SSH 접속

Termius를 실행하고 **Keychain > KEY**에서 **Import from key file**을 눌러 pem 파일을 임포트합니다. 올바르게 임포트 되었다면 **Export to host**를 눌러 Keychain을 등록합니다.

![image](https://github.com/user-attachments/assets/302b6497-9b7c-43c7-bb4e-7f3755ce81fc)

<br/>

Linux 인스턴스의 **퍼블릭 IPv4 주소**를 확인하고 Address에 입력합니다. General의 Label에는 원하는 접속명을 입력합니다.

![image](https://github.com/user-attachments/assets/b6f3e7b9-a2e3-4231-8ce3-702a880e2c4e)

Amazon Linux 2를 사용하므로 Username에는 **ec2-user**를 입력합니다. 그리고 Key에는 앞서 **등록한 키를 지정**합니다. 이 키는 접속할 Linux 인스턴스에 등록된 키와 동일해야 합니다. 모든 설정이 끝났다면 **Connect**를 눌러 접속합니다.

![image](https://github.com/user-attachments/assets/1bc3c1d5-9594-47c7-9ee7-661a60fea887)

정상적으로 연결되었다면 성공적으로 접속됩니다.

<br/><br/><br/>

### 3. 배포 서버 보안 그룹 (포트 개방)

AWS EC2 콘솔에서 실행 중인 빌드 서버 인스턴스를 선택합니다. 하단 정보에서 **보안 > 보안 그룹 링크**를 클릭합니다.

![image](https://github.com/user-attachments/assets/c6f6a34e-b8b5-43be-82a4-5d6d6489422d)

<br/>

**인바운드 규칙 > 인바운드 규칙 편집**을 선택합니다.

![image](https://github.com/user-attachments/assets/9f6ad9cc-8596-4e81-9ac3-051e13588b50)

<br/>

다음 규칙을 추가하여 외부에서 **8586 포트**로 접근 가능하게 합니다.

![image](https://github.com/user-attachments/assets/b20e6bc0-0653-45b4-9143-a23134e167a6)















