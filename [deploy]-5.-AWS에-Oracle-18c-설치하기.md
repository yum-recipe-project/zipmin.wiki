## 1. 초기 시스템 설정

### 1.1 루트 계정으로 전환

```
sudo su
```

<br/>

### 1.2 커널 파라미터 설정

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

<img src="https://github.com/user-attachments/assets/a96d91ac-0040-426b-b015-efd17786fce3" />

<img src="https://github.com/user-attachments/assets/6a44a676-e1a2-49bb-99bc-b96d38ad3a63" />

<br/><br/>

### 1.3 리소스 제한 설정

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

<img src="https://github.com/user-attachments/assets/21b602db-12b1-4988-81c7-c2eec1efbc9a" />

<img src="https://github.com/user-attachments/assets/ec5dae9c-6304-48ed-a987-3e35c01f5e22" />

<br/><br/>

### 1.4 의존 패키지 설치

오라클 설치에 필요한 패키지를 설치합니다.

```
yum install -y gcc libaio bc flex libnsl unzip net-tools
```

<img src="https://github.com/user-attachments/assets/c3925806-3298-4a19-9da2-da1af6defa03" />

<br/>

### 1.5 재부팅

적용을 위해서 리눅스를 재부팅합니다.

```
reboot now
```

1분 정도 기다린 후에 재접속합니다. 다음 명령어로 적용을 확인할 수 있습니다.

```
sudo su
```

```
/sbin/sysctl -p
```

<img src="https://github.com/user-attachments/assets/03de377e-29d1-4562-9e73-634cc81d6bf2" />

<img src="https://github.com/user-attachments/assets/83a25ec6-ce6e-4fc1-a242-d107edd316b9" />

<br/><br/><br/><br/>

## 2. 스왑 메모리 설정

Swap 메모리 할당을 위한 폴더를 생성합니다.

```
mkdir /swap_tmp
```

해당 디렉토리로 이동합니다.

```
cd /swap_tmp
```

dd 명령을 이용해서 swapfile 이라는 1024*2048 (2GB) 크기의 스왑 파일을 만듭니다. 약간의 지연이 발생할 수 있습니다.

```
dd if=/dev/zero of=/swap_tmp/swapfile bs=1024 count=2097152
```

mkswap 명령을 이용해서 swapfile에 스왑 공간을 쓰도록 만듭니다.

```
mkswap swapfile
```

다음 명령어로 스왑 파일을 즉시 활성화합니다.

```
swapon swapfile
```

<img src="https://github.com/user-attachments/assets/133e0902-c37e-4b89-8f5b-1a9f349ab1bb" />

<br/>

자동 마운트를 설정하여 부팅시 스왑 파일을 자동 인식하게 설정합니다.

```
vi /etc/fstab
```

파일의 맨 아래쪽의 다음 내용을 추가합니다.

```
/swap_tmp/swapfile     swap     swap    defaults    1 1
```

<img src="https://github.com/user-attachments/assets/c444ab78-e7ac-4527-a763-f4705c9b6970" />

<img src="https://github.com/user-attachments/assets/ca850e78-58ec-4d5b-aacf-1ecf8ab4a3d5" />

<br/>

설정이 끝났다면 재부팅 후 다음의 명령어로 스왑파일의 사용을 확인합니다.

```
reboot now
```

```
free -m
```

<img src="https://github.com/user-attachments/assets/4b1f8c9a-0e73-4cd9-a7ac-9f45cb3e1c3d" />

<br/><br/><br/><br/>

## 3. Oracle 18c XE 설치

### 3.1 설치 파일 업로드 및 준비

[Oracle 18c XE](https://www.oracle.com/database/technologies/express-edition-downloads.html)를 다운로드하고 FileZilla로 /home/ec2-user/ 경로에 업로드합니다.

이후 필요한 패키지를 설치합니다.

```
sudo su
```

```
yum install -y oracle-database-preinstall-18c
```

만약 위의 명령어에서 에러가 발생한다면 일단 넘어갑니다.

<img src="https://github.com/user-attachments/assets/36ac8cda-69f4-4933-b388-ec31bc479de1" />

<br/><br/>

### 3.2 설치 실행

```
rpm -ivh /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
```
<img src="https://github.com/user-attachments/assets/008f5a0b-c907-4c77-8546-378770e7004e" />

<br/>

#### * error: Failed dependencies: oracle-database-preinstall-18c is needed 에러

만약 앞선 명령어에서 에러가 발생하여 넘어갔다면 해당 에러가 발생할 수 있습니다.

그런 경우 의존성 오류를 무시하고 아래처럼 `--nodes` 옵션을 추가하여 강제로 설치하세요.

```
rpm -ivh --nodeps /home/ec2-user/oracle-database-xe-18c-1.0-1.x86_64.rpm
```

`oracle-database-preintall-18c` 패키지는 Oracle이 권장하는 사전 설정을 자동으로 적용하는 스크립트입니다.

하지만 해당 프로젝트에서는 커널 파라미터, 리소스 제한, 필요한 라이브러리 설치, 스왑 메모리 설정 등 그 내용을 수동으로 설정했으므로 `--nodeps` 옵션을 추가하여 rpm이 요구하는 의존성 검사를 생략할 수 있습니다.

<img src="https://github.com/user-attachments/assets/a0b758f5-0348-4a0b-87fc-11c6dbf4913d" />

<br/><br/>

### 3.3 설치 후 구성 실행

```
/etc/init.d/oracle-xe-18c configure
```

비밀번호를 입력하라는 메세지가 뜨면 사용할 비밀번호를 설정하세요. 꽤 오랜 시간이 걸립니다.



<br/><br/>

#### [SEVERE] Oracle Database 18c Express Edition requires a minimum of 1GB of physical memory (RAM) 에러

Oracle 18c XE 설치 중 발생하는 해당 오류는 물리 메모리가 1GB 이상이 아니면 설치를 차단하는 sefeguard 때문입니다.

따라서 인스턴스 메모리를 업그레이드 하는 것이 좋습니다. 만약 t2.nano (RAM 0.5GB)나 t2.micro (RAM 1GB) 라면 EC2 콘솔에서 해당 인스턴스를 중지하고 t3.small (RAM 2GB) 이상으로 인스턴스 유형을 변경해야 합니다.

* EC2 인스턴스를 중지
* 작업 > 인스턴스 설정 > 인스턴스 유형 변경 메뉴에서 업그레이드

이후 인스턴스를 재시작합니다. 인스턴스를 재시작하면 퍼블릭 IP가 변경되므로 다시 설정하고 접속합니다.

<br/><br/>

[FATAL] Error while executing "/opt/oracle/product/18c/dbhomeXE/ord/im/admin/ordlib.sql". Refer to "/opt/oracle/cfgtoollogs/dbca/XE/ordlib0.log" for more details. Error in Process: /opt/oracle/product/18c/dbhomeXE/perl/bin/perl

이는 Oracle Multimedia(ORD) 구성 중 내부 Perl 스크립트 실행 실패로 인한 문제입니다.
Oracle 18c에서 ORD는 더 이상 필수가 아니며, 대부분의 사용자는 이 기능 없이도 Oracle XE를 정상 사용 가능합니다.

Amazon Linux는 CentOS와 유사하지만, 모든 패키지가 기본 제공되진 않습니다. Oracle이 내부적으로 사용하는 Perl 스크립트를 실행하려면 추가 Perl 모듈 설치가 필요합니다.

1. 필요한 Perl 모듈 설치
bash
복사
편집
sudo yum install -y perl perl-DBI perl-DBD-SQLite
perl-DBD-Oracle은 Amazon Linux 기본 저장소에 없을 수 있으므로, DBD-SQLite만으로도 문제 해결이 되는 경우가 많습니다. Oracle 설치에 꼭 필요한 Perl 모듈은 perl + perl-DBI입니다.



<br/><br/><br/>

## 4. 설치 후 환경 설정

### 4.1 설치 파일 정리 (선택)

```
mkdir install
```

```
mv oracle* ./install/
```

혹은 필요없다면 삭제해도 됩니다.

```
rm oralce*
```

<img src="https://github.com/user-attachments/assets/f84342d9-6d8d-4568-9fcd-80f0cf02266b" />

<br/><br/>

### 4.2 Oracle 환경 변수 설정

```
exit
```
```
vi .bash_profile
```

파일의 맨 하단에 추가합니다.

```
# Oracle Settings
export ORACLE_HOME=/opt/oracle/product/18c/dbhomeXE
export ORACLE_BASE=/opt/oracle
export ORACLE_SID=XE
export PATH=$ORACLE_HOME/bin:$PATH
export NLS_LANG=AMERICAN_AMERICA.AL32UTF8
unset USERNAME
```

이후 bash_profile을 바로 적용합니다.

```
source .bash_profile
```

<img src="https://github.com/user-attachments/assets/d96d7ed0-b4e1-4176-9870-b95274c2652c" />


<img src="https://github.com/user-attachments/assets/5e4ef9dc-2247-4f84-bd3f-0743fd4c3064" />

<br/><br/>

### 4.3 오라클 세부 환경 설정 (네트워크 설정 변경)

```
sudo su
```

```
cd /opt/oracle/product/18c/dbhomeXE/network/admin
```

```
vi tnsnames.ora
```

HOST를 127.0.0.1로 수정합니다.

<img src="https://github.com/user-attachments/assets/e52c593a-870c-413f-9224-cddb49f85118" />

!!!!! 이 부분 디버깅 필요 !!!!

<br/><br/><br/>

## 5. Oracle 관리 명령 및 설정

### 5.1 SQL 접속

사용자로 전환합니다. sqlplus를 실행하고 서버를 한 번 죽였다가 살랍니다. 이 과정을 하지 않으면 재부팅 후 계속해서 ORA-27101: shared memory realm does not exist 에러가 발생하고 서버 실행이 되지 않습니다.

```
exit
```

```
sqlplus sys as sysdba
```

```
shutdown immediate
```

```
startup
```

<img src="https://github.com/user-attachments/assets/44d819d4-9a3a-41dc-b431-7b2f4c754b0c" />

<br/><br/>

### 5.2 원격 접속 허용

```
exit
```

```
sqlplus system/패스워드
```

```
EXEC DBMS_XDB.SETLISTENERLOCALACCESS(FALSE);
```

<img src="https://github.com/user-attachments/assets/df02c481-551f-4c9a-b4ff-598b3f1d2005" />

<br/><br/>

### 5.3 사용자 생성 및 권한 부여

```
ALTER SESSION SET "_ORACLE_SCRIPT"=true;
```

```
CREATE USER zipmin IDENTIFIED BY 패스워드;
```

```
GRANT CONNECT, RESOURCE, DBA TO zipmin;
```

<img src="https://github.com/user-attachments/assets/34b48f0b-d4a5-485d-b014-e691f0fe4276" />

