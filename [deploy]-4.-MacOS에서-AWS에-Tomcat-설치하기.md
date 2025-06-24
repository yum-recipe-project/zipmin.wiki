## 1. Tomcat 다운로드 및 업로드

### 1.1 Tomcat 다운로드

1. Apache Tomcat 공식 사이트 (https://tomcat.apache.org/) 에 접속합니다.
2. **Tomcat 10**을 선택합니다.
3. **tar.gz** 형식(리눅스용)을 다운로드합니다.

<br/>

### 1.2 업로드

FileZilla를 이용해 로컬에서 받은 Tomcat 압축 파일을 EC2 서버로 업로드합니다.

<img width="1124" alt="스크린샷 2025-06-23 오후 6 47 35" src="https://github.com/user-attachments/assets/4f98aae0-49dd-4e1c-b4b0-1f4204d61e85" />

<br/><br/><br/>

## 2. Tomcat 설치 및 설정

### 2.1 압축 해제

EC2에 접속한 후 다음 명령어로 압축을 풉니다. 명령어 작성시 올바른 버전으로 변경합니다.

```
tar -xvzf apache-tomcat-10.1.42.tar.gz
```

<img src="https://github.com/user-attachments/assets/3df90cdd-83ac-41a8-b9c9-26b313eba43f" />

<br/><br/>

### 2.2 포트 번호 수정

Tomcat 기본 포트는 8080입니다. 다른 포트(예: 8586)를 사용하려면 설정 파일을 수정해야 합니다.
conf 폴더의 server.xml 파일에서 69번째 줄의 내용을 8080에서 8586으로 수정합니다.

```
cd apache-tomcat-10.1.42/conf
```

```
vi server.xml
```

<img src="https://github.com/user-attachments/assets/f2b1d922-3d4d-4650-a28e-2127d2ac6485" />

<img src="https://github.com/user-attachments/assets/345cfbd1-f441-4241-bc93-9353e643255b" />

<br/><br/>

### 2.3 Tomcat 실행

Tomcat을 실행하려면 bin 디렉토리로 이동해서 스크립트를 실행합니다. 현재는 자동으로 내부에서 백그라운드로 실행합니다.

```
cd
```

```
cd apache-tomcat-10.1.42/bin/
```

```
./startup.sh
```

<img src="https://github.com/user-attachments/assets/ff482dfb-c4e1-4ae5-b4fb-6f455044ffcc" />

<br/><br/><br/>

## 3. AWS 보안 그룹 설정 (포트 개방)

### 3.1 EC2 대시보드에서 보안 그룹 확인

AWS EC2 콘솔에서 실행 중인 인스턴스 선택합니다. 하단 정보에서 보안 그룹 링크를 클릭합니다.

<img src="https://github.com/user-attachments/assets/c6ad6f6f-05af-4eb7-a829-d741a01f2638" />

**인바운드 규칙** 탭에서 **인바운드 규칙 편집**을 선택합니다.

<img src="https://github.com/user-attachments/assets/674ee99b-8d22-4f6b-a695-6257b6bfdbe0" />

<br/>

### 3.2 인바운드 규칙 추가 (Tomcat 포트)

다음 규칙을 추가하여 외부에서 8586 포트로 접근 가능하게 합니다.

<img src="https://github.com/user-attachments/assets/c6f90199-a324-4b5c-a99d-1715902ffea3" />

<br/><br/><br/>

## 4. 웹 브라우저 접속 확인

톰캣이 잘 실행되었고, 포트가 열려 있으면 아래 주소로 접속이 가능합니다. 퍼블릭 IPv4 DNS에 :8586을 붙여 실행합니다.

<img src="https://github.com/user-attachments/assets/f2a95409-7587-4757-9f33-4ec71bd4407c" />

