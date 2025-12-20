### 1. 배포 서버 인스턴스 생성

배포 서버의 인스턴스를 생성합니다. 이름 및 태그는 원하는 이름으로 작성합니다.

<img src="https://github.com/user-attachments/assets/6939581e-b300-4cd9-8bf9-0227f89578ae" />

<br/>

애플리케이션 및 OS 이미지에서 Amazon Linux 2를 선택하기 위해 **더 많은 AMI 찾아보기 > 커뮤니티 AMI**를 선택하여 다음을 검색합니다.

```
amzn2-ami-hvm
```

검색 결과에는 여러 개의 AMI가 뜨지만 다음 조건을 만족해야 공식 Amazon Linux2 입니다.

* **소유자 ID** : 137112412989 (Amazon 공식 계정)
* **AMI의 이름 패턴** : amzn2-ami-hvm-2.0.<날짜>.<빌드번호>-x86_64-gp2

이 조건을 만족하는 Amazon Linux 2 AMI는 다음과 같습니다.

<img src="https://github.com/user-attachments/assets/2f7e842d-ac73-4fdf-9ee0-ce0fcbbad29a" />

인스턴스 유형은 프리티어를 지원하는 t2.small을 선택합니다.

<img src="https://github.com/user-attachments/assets/486686e0-a968-4e74-9f21-80fcbf4b81ec" />





















