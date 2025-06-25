## 1. Termius로 Linux 인스턴스 연결

### 1.1 Termius 설치하기

MacOS에서 Linux 인스턴스에 연결하기 위해 Termius를 사용하는 것이 좋습니다. Termius는 App Store에서 다운로드 할 수 있습니다.

![image](https://github.com/user-attachments/assets/66b059b3-c541-46cb-9c55-fa0eff7bf070)

<br/>

### 1.2 Keychain 등록하기

Termius를 실행합니다.

1. Keychain > KEY에서 Import from key file을 눌러 pem 파일을 임포트합니다.

   ![image](https://github.com/user-attachments/assets/ca01af3f-2558-47c4-baf4-42907a2c7ed5)

2. 올바르게 임포트 되었는지를 확인하고 **Export to host**를 눌러 Keychain을 등록합니다.

   ![image](https://github.com/user-attachments/assets/1258ba12-00d6-4baa-a4e3-bd148b5de001)

<br/>

### 1.3 Linux 인스턴스에 연결하기

1. Linux 인스턴스의 퍼블릭 IPv4 주소를 확인하고 Address에 입력합니다. General의 Label에는 원하는 접속명을 입력합니다.

   ![image](https://github.com/user-attachments/assets/93f641dc-02db-4a82-b9f1-25b6c318755a)

2. AWS를 사용하므로 Username에는 ec2-user를 입력합합니다. 그리고 Key에는 앞서 등록한 키를 지정합니다. 이 키는 접속할 Linux 인스턴스에 등록된 키와 동일해야 합니다. 모든 설정이 끝났다면 **Connect**를 눌러 접속합니다.

   ![image](https://github.com/user-attachments/assets/e05911f6-b307-4088-8e4f-14d1283557af)

3. 정상적으로 접속되었다면 다음의 화면이 보입니다.

   <img src="https://github.com/user-attachments/assets/28cedf15-0996-4938-b0f5-d7f0231c3e05" />


<br/><br/><br/><br/>

## 2. FileZilla로 파일 전송

### 2.1 FileZilla 설치하기

FileZilla는 FileZilla 공식 사이트 (https://filezilla-project.org/) 에서 다운로드 할 수 있습니다.

<br/>

### 2.2 FileZilla로 Linux 인스턴스로 파일 전송하기

1. FileZilla를 실행하고 왼쪽 상단에 위치한 사이트 관리자 아이콘을 클릭합니다.
2. 사이트 관리자에서 새 사이트를 클릭합니다.

   ![image](https://github.com/user-attachments/assets/d5a05bf0-d18d-4857-8578-909b029f5abc)

3. 아래와 같이 정보를 입력하고 연결을 클릭합니다.

   ![image](https://github.com/user-attachments/assets/63415888-51be-455e-8b9f-c3972ca67963)

4. 정상적으로 연결되었다면 Linux 인스턴스로 파일을 전송할 수 있습니다.