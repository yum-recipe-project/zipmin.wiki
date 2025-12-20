### 1. 빌드 서버 인스턴스 생성

빌드 서버의 인스턴스를 생성합니다. 이름 및 태그는 원하는 이름으로 작성합니다.

![image](https://github.com/user-attachments/assets/e41589c2-18e6-4ed5-966d-753e9d60f36c)

<br/>

애플리케이션 및 OS 이미지의 Quick Start에서 **Ubuntu**를 선택합니다. 아키텍처는 **64비트**를 선택합니다.

![image](https://github.com/user-attachments/assets/ebacc58c-5f04-441e-b5ce-1dbf6a026857)

<br/>

인스턴스 유형은 프리티어를 지원하는 **t3.micro**를 선택합니다.

![image](https://github.com/user-attachments/assets/cd832712-a5e5-4d67-b18e-16d81cb8af0f)

<br/>

키 페어를 설정합니다. 기존의 키 페어가 없는 경우 **새 키 페어 생성**을 선택합니다. 새롭게 키 페어를 생성하는 경우 pem 파일이 다운로드 되는데, 다운로드 된 pem 파일은 경로를 알고 있는 안전한 폴더에 옮겨놓는 것을 권장합니다.

![image](https://github.com/user-attachments/assets/573d89c8-4d38-421b-82ce-a0bff6dfbcd9)

<br/>

스토리지 구성은 **30GB**로 설정합니다.

![image](https://github.com/user-attachments/assets/f6567d36-e339-4c85-9455-320342673d6b)

<br/><br/><br/>

### 2. 빌드 서버 SSH 접속

Termius를 실행하고 **Keychain > KEY**에서 **Import from key file**을 눌러 pem 파일을 임포트합니다. 올바르게 임포트 되었다면 **Export to host**를 눌러 Keychain을 등록합니다.

![image](https://github.com/user-attachments/assets/1c7dbbed-fcc1-4ce3-93a1-b5609cbd4d6b)

<br/>

Linux 인스턴스의 **퍼블릭 IPv4 주소**를 확인하고 Address에 입력합니다. General의 Label에는 원하는 접속명을 입력합니다.

![image](https://github.com/user-attachments/assets/c74ed4ec-2c7d-4ffd-a909-7f900ec6181b)

<br/>

Ubuntu를 사용하므로 Username에는 **ubuntu**를 입력합니다. 그리고 Key에는 앞서 등록한 키를 지정합니다. 이 키는 접속할 Linux 인스턴스에 등록된 키와 동일해야 합니다. 모든 설정이 끝났다면 **Connect**를 눌러 접속합니다.

![image](https://github.com/user-attachments/assets/9ac31e79-df42-4c46-a00b-b16be41be0a8)

정상적으로 연결되었다면 성공적으로 접속됩니다.

<br/><br/><br/>

### 3. 빌드 서버 보안 그룹 설정 (포트 개방)

AWS EC2 콘솔에서 실행 중인 빌드 서버 인스턴스를 선택합니다. 하단 정보에서 **보안 > 보안 그룹 링크**를 클릭합니다.

![image](https://github.com/user-attachments/assets/66f20e26-7e6b-45ed-ab3f-a107b214a1cd)

<br/>

**인바운드 규칙 > 인바운드 규칙 편집**을 선택합니다.

![image](https://github.com/user-attachments/assets/26ab368d-a62a-482a-9dd8-1ebfc875585e)

<br/>

다음 규칙을 추가하여 외부에서 8081 포트로 접근 가능하게 합니다.

![image](https://github.com/user-attachments/assets/a83cc564-51f8-4c22-9eb8-faf5287b72fc)



