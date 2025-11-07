## 개요

Amazon Linux 2를 사용하려 할 때 Quick Start 화면에서는 보이지 않고, Marketplace나 Community AMI에는 비슷한 이름의 이미지가 많아 혼동되는 경우가 있습니다. 이 글에서는 Amazon 공식 계정에서 배포한 Amazon Linux 2를 올바르게 선택하는 방법을 설명합니다.

<br/><br/>

## 1. Amazon Linux 2 검색하기

### 1.1 Application and OS Images 이동

EC2 > Launch instance > Application and OS Images > 더 많은 AMI 찾아보기를 선택합니다.

![image](https://github.com/user-attachments/assets/1eab74a7-bd5f-4685-94ac-237eb9fa9fa9)

<br/>

### 1.2 Community AMI 검색

상단의 Community AMIs 탭을 선택하고, 검색창에 다음을 입력합니다:

```
amzn2-ami-hvm
```

![image](https://github.com/user-attachments/assets/ed7976f9-420e-438f-a1df-532b640f23f2)

<br/><br/><br/>

## 2. 공식 AMI 선택하기

검색 결과에는 여러 개의 AMI가 뜨지만 다음 조건을 만족해야 공식 Amazon Linux 2입니다.

* 소유자 ID :  137112412989(Amazon 공식 계정)
* AMI의 이름 패턴 : amzn2-ami-hvm-2.0.<날짜>.<빌드번호>-x86_64-gp2

이 조건을 만족하는 Amazon Linux 2 AMI는 다음과 같습니다.

![image](https://github.com/user-attachments/assets/72f68c79-6871-47f0-b281-d224efe5110e)



