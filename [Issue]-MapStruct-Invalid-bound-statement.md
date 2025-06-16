### 개요

이클립스를 사용하여 프로젝트를 진행하던 중 MapStruct Invalid bound statement error가 간헐적으로 발생하였다.<br/>
이에 해당 에러가 발생하는 원인을 분석하고 기록하고자 한다.

<br/>

### 문제 상황

프로젝트를 실행시키려는데, 분명히 MapStruct만 사용하고 있었고 MyBatis는 아예 의존성에서도 제거했는데도 다음과 같은 오류가 발생했다.

```java
Invalid bound statement (not fount): com.project.zipmin.mapper.UserMapper.toEntity
```

이는 UserMapper가 MapStruct 인터페이스인데, 컴파일 결과 UserMapperImpl이 생성되지 않았거나, Spring Bean으로 등록되지 않아서 생긴 문제이다.

그래서 다음 5가지 사항을 점검해보았다.

<br/>

<b>1. UserMapper에 @Mapper(componentModel = “spring”)이 붙었는지 확인</b>

```java
package com.project.zipmin.mapper;

import org.mapstruct.Mapper;

@Mapper(componentModel = "spring")
public interface UserMapper {
    User toEntity(UserRequestDTO dto);
}
```

이게 없으면 Spring이 @Autowired로 주입하지 못한다.

<br/>

<b>2. MapStruct가 UserMapperImpl을 실제로 생성했는지 확인</b>

빌드 후 아래 경로에 파일이 생겨야 정상이다:

```java
build/generated/sources/annotationProcessor/java/main/com/project/zipmin/mapper/UserMapperImpl.java
```

없으면:
* build.gradle에 annotationProcessor 누락됐거나
* annotation Processing 꺼져 있음

<br/>

<b>3.  Gradle 의존성 설정 확인<b>

```
annotationProcessor ‘org.mapstruct:mapstruct-processor:1.5.3.Final’
implementation ‘org.mapstruct:mapstruct:1.5.3.Final’
```

<br/>

<b>4.  강제로 재빌드</b>

```
./gradlew clean build
```

<br/>

<b>5.  UserServiceImpl에서 @Autowired 주입하는 코드 확인</b>

```
@Service
@RequiredArgsContructor
public class UserServiceImpl implements UserService {
    private final UserMapper userMapper;
}
```

<br/>

그럼에도 여전히 동일한 오류가 발생했다.

<br/>

### 문제 해결

현재 상태는 다음과 같다:

* MapStruct만 사용하고 있고 MyBatis 제거 완료
* UserMapper에 @Mapper(componentModel = "spring") 명확히 붙어 있음
* UserMapperImpl.java도 build/generated/...에 정상 생성됨
* build.gradle에도 annotationProcessor 제대로 있음
* 이클립스에서 실행 중이고, 관련 설정(Annotation Processing 등)도 확인했음

이클립스에서 가장 자주 터지는 MapStruct 오류는 generated source 디렉토리를 Spring이 컴포넌트 스캔 대상에서 제외하거나 classpath에 안 올라간 경우이다.

<br/>

<b>1.  프로젝트 빌드 자동화(Automatic Build) 껐다 켜기</b>

* Project > BuildAutomatically 체크 해제 후 다시 체크
* Project > Clean으로 전체 프로젝트 클린 후 다시 빌드

<br/>

<b>2.  build/generated 경로를 Source Folder로 등록</b>

등록하지 않으면 Spring이 classpath에서 해당 Bean을 찾지 못한다.

* build/generated/sources/annotationProcessor/java/main 우클릭
* Build Path > Use as Source Folder 선택

등록되면 프로젝트 src 폴더처럼 노란색 폴더 아이콘으로 변경된다.

<br/>

<b>3.  혹시라도 Eclipse에서 UserMapperImpl이 빨간줄인 경우</b>

Eclipse가 새로 생성된 클래스를 인식하지 못하는 경우이다.

* Project > Clean 또는 Eclipse 재시작 후 다시 빌드

<br/>

이후 정상적으로 동작한다.





