## 0. 사전 조건

* EC2 인스턴스: Amazon Linux, CentOS, Oracle Linux 등 RedHat 계열
* JDK 사전 설치 필요 (이미 설치한 경우 생략 가능)
* Oracle 18c XE 설치 파일을 로컬에서 미리 다운로드

<br/><br/><br/>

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

<br/>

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

<br/>

### 1.4 의존 패키지 설치

오라클 설치에 필요한 패키지를 설치합니다.

```
yum install -y gcc libaio bc flex libnsl unzip net-tools
```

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

<br/><br/><br/>

## 2. 스왑 메모리 설정

Swap 메모리 할당을 위한 폴더를 생성합니다.

```
sudo su
```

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

자동 마운트를 설정하여 부팅시 스왑 파일을 자동 인식하게 설정합니다.

```
vi /etc/fstab
```

파일의 맨 아래쪽의 다음 내용을 추가합니다.

```
/swap_tmp/swapfile     swap     swap    defaults    1 1
```

설정이 끝났다면 재부팅 후 다음의 명령어로 스왑파일의 사용을 확인합니다.

```
reboot now
```

```
free -m
```

<br/><br/><br/>

## 3. Oracle 18c XE 설치









