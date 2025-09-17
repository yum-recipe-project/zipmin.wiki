### 개요

AWS에서 인스턴스를 생성하다 보면 Amazon Linux 2를 찾기 힘들 때가 있습니다. Quick Start 화면에는 보이지 않고, Marketplace나 Community AMI 쪽에는 이름이 비슷한 이미지들이 너무 많아서 헷갈리기 쉽죠.
AWS에서 Amazon Linux 2를 선택할 때는 유사한 이름의 Community AMI가 많아 혼동하기 쉽습나디.<br/>
따라서 반드시 Amazon 공식 계정에서 배포한 이미지를 선택해야 합니다.

<br/><br/>



**Application and OS Images**에서 **더 많은 AMI 찾아보기**를 선택합니다.

![image](https://github.com/user-attachments/assets/9fa2677e-255f-4428-910a-dbf39c52c6d2)

커뮤니티 AMI 탭을 선택하고 amzn2-ami-hvm를 검색합니다

![image](https://github.com/user-attachments/assets/ed7976f9-420e-438f-a1df-532b640f23f2)

여러 개가 뜨는데, 반드시 Amazon 공식 계정 (137112412989) 의 이미지를 선택해야 함.

공식 Amazon Linux 2 AMI 이름은 다음과 같은 형식:

amzn2-ami-hvm-2.0.<날짜>.<빌드번호>-x86_64-gp2


예) amzn2-ami-hvm-2.0.20250306.0-x86_64-gp2

Free tier eligible (무료) 표시가 있음.

![image](https://github.com/user-attachments/assets/72f68c79-6871-47f0-b281-d224efe5110e)



