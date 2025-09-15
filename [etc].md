1. AWS Lixux 2023에서 AWS Linux 2로 변경 (필요한 과정인지 모르겠음)

<img width="575" alt="스크린샷 2025-06-24 오후 11 16 43" src="https://github.com/user-attachments/assets/2ac29232-4ff2-4f37-a650-0352cf8033fe" />

위의 내용을 보고 AWS Linux 2로 변경하기는 했었으나 똑같은 곳에서 똑같이 오류가 났고 결국은 아래 방법대로 해서 된거여서

AWS Linux2로 변경하고 아래 방법으로 해서 해결이 된건지 아니면 AWS Linux2 와는 상관없이 아래 방법으로 해서 된건지 현재로서는 알 수 없음


<br/><br/><br/><br/><br/>

🔹 1. 필수 패키지 설치 (root 사용자에서 실행)
이거 밑에 한줄임 이거 백슬래시 각 문장 뒤에 적어놨는데 깃허브가 없앤거임

yum install -y perl perl-DBI perl-DBD-SQLite libaio bc net-tools \
compat-libcap1 compat-libstdc++-33 ksh libaio-devel libstdc++-devel \
smartmontools xorg-x11-utils xorg-x11-xauth

🔹 2. Oracle Preinstall 패키지 강제 설치

rpm -ivh --nodeps oracle-database-preinstall-18c-1.0-1.el7.x86_64.rpm
📌 이걸로 /etc/redhat-release 의존성 무시하고 설치 성공.

🔹 3. Oracle XE 설치

rpm -ivh /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
