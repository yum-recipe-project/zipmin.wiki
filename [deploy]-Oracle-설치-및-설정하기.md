### 1. 커널 파라미터 설정

배포 서버의 루트 계정으로 접속합니다.

```
sudo su
```

커널 파라미터를 영구적으로 설정하기 위해 다음 설정 파일을 편집기에서 엽니다.

```
vi /etc/sysctl.conf
```

파일의 맨 아래에 다음 내용을 추가합니다.

```
fs.aio-max-nr = 1048576
fs.file-max = 6815744
#kernel.shmall = 2097152
#kernel.shmmax = 536870912
kernel.shmmni = 4096
kernel.sem = 250 32000 100 128
net.ipv4.ip_local_port_range = 9000 65500
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576
```

<br/><br/><br/>

### 2. 리소스 제한 설정

루트 계정으로 접속합니다.

```
sudo su
```

리소스 사용 한도를 설정하기 위한 파일을 편집기에서 엽니다.

```
vi /etc/security/limits.conf
```

파일의 맨 아래에 다음 내용을 추가합니다.

```
oracle soft nproc 2047
oracle hard nproc 16384
oracle soft nofile 1024
oracle hard nofile 65536
oracle soft stack 10240
```

<br/><br/><br/>

### 3. 의존 패키지 설치

루트 계정으로 접속합니다.

```
sudo su
```

오라클 설치에 필요한 패키지를 설치합니다.

```
yum install -y gcc libaio bc flex libnsl unzip net-tools
```

설정이 끝났다면 재부팅한 후 적용을 확인합니다.

```
reboot now
```

```
sudo su
```

```
/sbin/sysctl -p
```

<br/><br/><br/>

### 4. 스왑 메모리 할당

루트 계정으로 접속합니다.

```
sudo su
```

스왑 메모리 할당을 위한 폴더를 생성하고 해당 폴더로 이동합니다.

```
mkdir /swap_tmp
```

```
cd /swap_tmp
```

dd 명령을 이용해서 swapfile이라는 1024×2024 (2GB) 크기의 스왑 파일을 만듭니다. 약간의 지연이 발생할 수 있습니다.

```
sudo dd if=/dev/zero of=/swapfile bs=128M count=32
```

mkswap 명령을 이용해서 swapfile에 스왑 공간을 쓰드록 만들고 해당 파일을 즉시 활성화합니다.

```
mkswap swapfile
```

```
swapon swapfile
```

자동 마운트를 설정하여 부팅 시 스왑 파일을 자동 인식하도록 설정하기 위해 편집기에서 파일을 엽니다.

```
sudo vi /etc/fstab
```

파일의 마지막 줄에 아래 내용을 추가하고 저장합니다.

```
/swap_tmp/swapfile     swap     swap    defaults    1 1
```

설정이 끝났다면 재부팅 한 후 스왑 파일의 사용을 확인합니다.

```
reboot now
```

```
free -m
```

<br/><br/><br/>

### 5. Oracle 18c XE 설치

#### <u>5.1 설치 파일 업로드 및 준비</u>

**Oracle 18c XE**를 다운로드 하여 `/home/ec2-user/` 경로에 업로드하고 루트 계정으로 접속합니다.

```
sudo su
```

필요한 패키지를 설치합니다. 만약 아래의 명령어에서 에러가 발생한다면 일단 넘어갑니다.

```
yum install -y oracle-database-preinstall-18c
```

**oracle-database-preinstall-18c** 패키지는 Oracle이 권장하는 사전 설정을 자동으로 적용하는 스크립트입니다. 하지만 여기서는 커널 파라미터, 리소스 제한, 필요한 라이브러리 설치, 스왑 메모리 등 그 내용을 수동으로 설정했으므로 생략 가능합니다.

<br/>

#### <u>5.2 설치 실행</u>

Oracle Database XE 18c RPM 패키지를 설치합니다.

```
rpm -ivh /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
```

앞서 **oracle-database-preinstall-18c** 패키지 설치에서 에러가 발생해 넘어갔다면 위의 명령어에서 **Failed dependencies: oracle-database-preinstall-18c is needed 에러**가 발생할 수 있습니다. 그런 경우 `--nodes` 옵션을 추가하여 의존성 오류를 무시하고 강제로 설치합니다.

```
rpm -ivh --nodeps /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
```

<br/>

#### <u>5.3 설치 후 구성 실행</u>

비밀번호를 입력하라는 메세지가 뜨면 사용할 비밀번호를 설정하세요. 꽤 오랜 시간이 걸립니다.

```
/etc/init.d/oracle-xe-18c configure
```

<br/><br/><br/>

### 6. 설치 파일 정리

루트 계정으로 접속합니다.

```
sudo su
```

폴더를 생성해 설치 파일을 이동합니다.

```
mkdir install
```

```
mv oracle* ./install/
```

혹은 필요 없다면 삭제해도 됩니다.

```
rm oralce*
```

<br/><br/><br/>

### 7. Oracle 환경 변수 설정

사용자로 전환합니다.

```
exit
```

환경 변수를 설정하기 위한 파일을 편집기에서 엽니다.

```
vi .bash_profile
```

파일의 맨 아래에 다음 내용을 추가합니다.

```
# Oracle Settings
export ORACLE_HOME=/opt/oracle/product/18c/dbhomeXE
export ORACLE_BASE=/opt/oracle
export ORACLE_SID=XE
export PATH=$ORACLE_HOME/bin:$PATH
export NLS_LANG=AMERICAN_AMERICA.AL32UTF8
unset USERNAME
```

이후 파일의 변경 내용을 바로 적용합니다.

```
source .bash_profile
```

<br/>

### 8. 오라클 세부 환경 설정 (네트워크 설정 변경)

루트 계정으로 접속합니다.

```
sudo su
```

네트워크 설정 파일이 모여있는 디렉토리로 이동합니다.

```
cd /opt/oracle/product/18c/dbhomeXE/network/admin
```

리스너를 설정하기 위한 파일을 편집기에서 엽니다.

```
vi listener.ora
```

다음과 같이 HOST를 **127.0.0.1**로 수정합니다.

```
DEFAULT_SERVICE_LISTENER = XE

LISTENER =
	(DESCRIPTION_LIST =
	(DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = 127.0.0.1)(PORT = 1521))
		(ADDRESS = (PROTOCOL = IPC)(KEY = EXTPROC1521))
	)
)
```

이번에는 접속 별칭을 정의하기 위한 파일을 편집기에서 엽니다.

```
vi tnsnames.ora
```

다음과 같이 HOST를 **127.0.0.1**로 수정합니다.

```
XE =
	(DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)(HOST = 127.0.0.1)(PORT = 1521))
		(CONNECT_DATA =
			(SERVER = DEDICATED)
			(SERVICE_NAME = XE)
		)
	)

LISTENER_XE =  (ADDRESS = (PROTOCOL = TCP)(HOST = 127.0.0.1)(PORT = 1521))
```

<br/><br/><br/>

### 9. SQL 접속

사용자로 전환합니다.

```
exit
```

SQL을 실행합니다. 비밀번호는 앞서 설정했던 비밀번호를 입력합니다.

```
sqlplus sys as sysdba
```

서버를 한 번 죽였다가 살립니다. 이 과정을 하지 않으면 재부팅 후 계속해서 **ORA-27101: shared memory realm does not exist 에러**가 발생하고 서버 실행이 되지 않습니다.

```
shutdown immediate
```

```
startup
```

SQL을 종료합니다.

```
exit
```

<br/><br/><br/>

### 10. 원격 접속 허용

SQL을 system 계정으로 접속합니다.

```
sqlplus system/패스워드
```

Oracle Database의 XDB 보안 설정을 변경하여 리스너 접근 범위를 로컬 전용에서 외부 허용으로 변경합니다.

```
EXEC DBMS_XDB.SETLISTENERLOCALACCESS(FALSE);
```

<br/>

### 11. 사용자 생성 및 권한 부여

필요한 사용자 계정을 생성하고 권한을 부여합니다.

```
ALTER SESSION SET “_ORACLE_SCRIPT"=true;
CREATE USER 계정명 IDENTIFIED BY 패스워드;
GRANT CONNECT, RESOURCE, DBA TO 계정명;
```

이로써 Oracle 설치 및 설정이 완료됩니다.

일단 CDB/PDB 방식이라고 해서 xepdb1 같은 SERVICE_NAME 방식으로 접근해야 한다고 함
그래서 application.properties를 프라이빗 IPv4 주소 이용해서 수정해줌
그리고 파일은 폴더를 ec2-user 안에 database 만들어서 sql 옮겨줬음
일단 ec2에서 sysdba로 진입해서
sqlplus / as sysdba
그 후 PDB로 전환하고
ALTER SESSION SET CONTAINER = xepdb1;
그다음 계정 생성함 위에꺼 (계정생성할 때 첫줄 세션은 안한듯 ……? 잘 모르겠음)
그리고 나음에 접근할때는 프라이빗 ipv4 로 접근
sqlplus zipmin/1234@//172.31.38.43:1521/xepdb1

이후 sql 파일 실행하니까 적용됨