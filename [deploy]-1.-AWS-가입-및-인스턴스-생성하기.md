## 1. Amazon Web Service 가입

### 1.1 AWS 회원가입하기

AWS는 Amazon Web Service 공식 사이트 (https://aws.amazon.com/ko/) 에서 회원가입할 수 있습니다.

<br/><br/><br/>

## 2. AWS 인스턴스 생성

### 2.1 AWS 인스턴스 생성하기

1. 인스턴스를 새롭게 생성합니다. 이름 및 태그는 원하는 이름으로 작성합니다.

   ![image](https://github.com/user-attachments/assets/90566e04-bcd8-4158-a70f-6b2b1ebc7d8c)

2. 애플리케이션 및 OS 이미지는 Amazon Linux 2를 선택합니다. Amazon 2023에서는 Oracle 18c XE가 지원되지 않으며 DBCA 단계에서 라이브러리 결손으로 인해 최종적으로 설치가 실패합니다. Amazon Linux 2를 선택하는 방법은 [[deploy] Amazon Linux 2 공식 AMI 선택하기](https://github.com/yum-recipe-project/zipmin/wiki/%5Bdeploy%5D-Amazon-Linux-2-%EA%B3%B5%EC%8B%9D-AMI-%EC%84%A0%ED%83%9D%ED%95%98%EA%B8%B0)를 참고하세요.

   ![image](https://github.com/user-attachments/assets/1a42e58d-8c30-46f6-864e-0e2ac90fe78e)

3. 추후에 Oracle 18c를 설치하기 위해 t2.small을 선택합니다.

    <img src="https://github.com/user-attachments/assets/72eede0a-546b-49b7-b50d-3c1457416b26" />

4. 키 페어를 설정합니다. 기존의 키 페어가 없는 경우 **새 키 페어 생성**을 클릭합니다.

   ![image](https://github.com/user-attachments/assets/855c156b-daf0-42cc-a570-bc73e850eeac)

5. 새롭게 키 페어를 생성하는 경우 다음의 절차에 따릅니다. 이때 pem 파일이 다운로드 되는데, 다운로드 된 pem 파일은 경로를 알고 있는 안전한 폴더에 옮겨놓는 것을 권장합니다.

   ![image](https://github.com/user-attachments/assets/5c20df16-be65-42d4-8c0e-76d75f81d56a)

6. 스토리지 구성은 30GB로 설정합니다. 설명에서 볼 수 있듯 가입한 첫 1년 동안은 월별 750시간, 스토리지 30기가를 무료로 사용할 수 있습니다.

   ![image](https://github.com/user-attachments/assets/dcb8c6a3-d856-43af-a398-3ebec428a112)

7. **인스턴스 시작**을 누르면 다음과 같이 인스턴스가 시작됩니다.

   ![image](https://github.com/user-attachments/assets/7b8d509c-d577-4295-a08a-e4d59693ed7c)