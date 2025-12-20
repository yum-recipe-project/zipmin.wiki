## 1. AWS에 OpenJDK 설치

### 1.1 설치 가능한 오픈 자바 확인하기

AWS에 OpenJDK를 설치할 경우 버전은 항상 달라질 수 있습니다. 따라서 설치에 앞서 설치 가능한 OpenJDK를 확인해야 합니다. root로 사용자를 변경하고 설치 가능한 OpenJDK 17버전을 확인할 수 있습니다.

```
sudo su
```

```
yum list java-17*
```

<img src="https://github.com/user-attachments/assets/3da55d77-d942-4e57-94a1-7940bdd88b03" />

java-17-***-devel.x86_64 항목을 확인합니다.

<br/>

### 1.2 OpenJDK 설치하기

명령어로 앞서 확인한 항목을 설치합니다. 만약 처음 설치한다면 설치가 진행되고, 이미 설치되어 있다면 아래와 같이 출력될 것입니다. 설치에 성공하면 Complete! 라는 문장이 출력됩니다.

```
yum install -y java-17-***-devel.x86_64
```

<img src="https://github.com/user-attachments/assets/65caf50a-9931-47c8-8a56-e55edea96a24" />

<br/><br/>

### 1.3 설치 버전 확인하기

설치가 완료되었다면 명령어로 설치 버전을 확인할 수 있습니다.

```
java -version
```

```
javac -version
```

<img src="https://github.com/user-attachments/assets/66535cc3-5355-4a1a-94ba-a52a8e3e97d4" />

<br/><br/>

### 1.4 인스턴스의 Java 버전을 17로 변경하기

인스턴스의 Java 버전을 17로 변경할 수 있습니다. `Enter to keep the current selection, or type selection number:` 에는 엔터키를 입력하세요.

```
/usr/sbin/alternatives --config java
```

<img src="https://github.com/user-attachments/assets/e115634f-c3d6-4d15-91a8-2ed021c61c20" />

<br/><br/><br/><br/>

## 2. 자바 홈 설정

### 2.1 경로 확인하기

명령어 `which javac` 는 시스템에서 javac 명령어의 위치를 확인하는 명령어입니다. 이는 javac가 설치된 경로를 반환합니다. 그리고 명령어 `readlink -f /usr/bin/javac` 는 usr/bin/javac에 대한 심볼릭 링크의 실제 경로를 확인하는 명령어입니다. -f 옵션은 파일이 실제로 존재하지 않아도 전체 경로를 반환하도록 합니다.

```
exit
```

```
which javac
```

```
readlink -f /usr/bin/javac
```

<img src="https://github.com/user-attachments/assets/c953a406-a022-411e-8ac7-80e8af9ff6dd" />

`/usr/lib/jvm/java-17-amazon-corretto.x86_64` 결과를 복사합니다. 버전은 다를 수 있습니다.

<br/>

### 2.2 .bash_profile에 자바 환경변수 등록하기

bash_profile 파일을 엽니다.

```
vi .bash_profile
```

<img src="https://github.com/user-attachments/assets/f46f47be-733e-48d4-8277-d5f0d3f44b9d" />

<br/>

파일의 하단에 위에서 복사한 결과를 입력합니다. 명령어 입력 시 좌우에 공백이 있으면 안됩니다.

```
# JDK Settings
export JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto.x86_64
```

<img src="https://github.com/user-attachments/assets/5eda4106-8c1e-4655-8816-b08c6d097891" />

<br/>

바로 적용한 후 적용되었는지 확인할 수 있습니다.

```
source .bash_profile
```

```
echo $JAVA_HOME
```

<img src="https://github.com/user-attachments/assets/f1dca09c-a5a9-4db2-8868-acba41694888" />

<br/><br/><br/><br/>

## 3. Java 프로그램 실행해보기

### 3.1 Java 파일 생성하기

이제 OpenJDK 설치가 완료되었습니다. 정상적으로 설치되었는지 확인하기 위해 간단한 Java 프로그램을 실행해봅니다.

우선 **JavaTest** 폴더를 만들고 그 하위에 **HelloLinux.java** 파일을 생성합니다.

```
mkdir JavaTest
```

```
cd JavaTest/
```

```
vi HelloLinux.java
```

<img src="https://github.com/user-attachments/assets/5d0f6a02-cb54-46e5-bf92-5c003ae40b43" />

<br/>

HelloLinux.java 파일에는 다음을 입력합니다.

```java
public class HelloLinux {
    public static void main(String[] args) {
        System.out.println("Hello Linux");
        System.out.println("안녕? 레드햇 리눅스..!!");
    }
}
```

### 3.2 Java 파일 실행하기

생성한 Java 파일을 실행합니다.

```
javac HelloLinux.java
```

```
java HelloLinux.java
```

<img src="https://github.com/user-attachments/assets/eb15cdb6-a0ae-47dd-b447-f2991b93037b" />


