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

![image](https://github.com/user-attachments/assets/c0aea5d1-1ff1-4e99-ba2f-ca97af40624e)

<br/>

### 1.3 설치 버전 확인하기

설치가 완료되었다면 명령어로 설치 버전을 확인할 수 있습니다.

```
java -version
```

```
javac -version
```

![image](https://github.com/user-attachments/assets/bf3765c2-8a52-44bb-9fd7-5683f0c4840d)

<br/>

### 1.4 인스턴스의 Java 버전을 17로 변경하기

인스턴스의 Java 버전을 17로 변경할 수 있습니다. `Enter to keep the current selection, or type selection number:` 에는 엔터키를 입력하세요.

```
/usr/sbin/alternatives --config java
```

![image](https://github.com/user-attachments/assets/49359d88-cfdf-402c-befe-4a5fd0faafb8)

<br/><br/><br/>

## 2. 자바 홈 설정

### 2.1 경로 확인하기

명령어 `which javac` 는 시스템에서 javac 명령어의 위치를 확인하는 명령어입니다. 이는 javac가 설치된 경로를 반환합니다. 그리고 명령어 `readlink -f /usr/bin/javac` 는 usr/bin/javac에 대한 심볼릭 링크의 실제 경로를 확인하는 명령어입니다. -f 옵션은 파일이 실제로 존재하지 않아도 전체 경로를 반환하도록 합니다.

```
which javac
```

```
readlink -f /usr/bin/javac
```

![image](https://github.com/user-attachments/assets/e702a0b4-d73c-4ba4-8fa3-3cc011b26e42)

`/usr/lib/jvm/java-17-amazon-corretto.x86_64` 결과를 복사합니다. 버전은 다를 수 있습니다.

<br/>

### 2.2 .bash_profile에 자바 환경변수 등록하기

bash_profile 파일을 엽니다.

```
vi .bash_profile
```

![image](https://github.com/user-attachments/assets/38a47f4b-3439-4908-b352-4cd0254cb425)

파일의 하단에 위에서 복사한 결과를 입력합니다. 명령어 입력 시 좌우에 공백이 있으면 안됩니다.

```
export JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto.x86_64
```

![image](https://github.com/user-attachments/assets/fb55ba8d-b2f6-46ff-9694-f1e5e6b91bb3)

바로 적용한 후 적용되었는지 확인할 수 있습니다.

```
source .bash_profile
```

```
echo $JAVA_HOME
```

![image](https://github.com/user-attachments/assets/a978c302-413d-440a-81a5-bce9ef36c779)

<br/><br/><br/>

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

![image](https://github.com/user-attachments/assets/7498961b-c1d5-4f86-8474-b31973a8eaec)

