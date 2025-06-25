1. AWS Lixux 2023에서 AWS Linux 2로 변경 (필요한 과정인지 모르겠음)






🔹 1. 필수 패키지 설치 (root 사용자에서 실행)

yum install -y perl perl-DBI perl-DBD-SQLite libaio bc net-tools \
compat-libcap1 compat-libstdc++-33 ksh libaio-devel libstdc++-devel \
smartmontools xorg-x11-utils xorg-x11-xauth

🔹 2. Oracle Preinstall 패키지 강제 설치

rpm -ivh --nodeps oracle-database-preinstall-18c-1.0-1.el7.x86_64.rpm
📌 이걸로 /etc/redhat-release 의존성 무시하고 설치 성공.

🔹 3. Oracle XE 설치

rpm -ivh /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
