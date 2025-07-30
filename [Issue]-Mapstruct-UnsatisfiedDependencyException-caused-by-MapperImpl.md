## 개요

MapStruct는 @Mapper 인터페이스를 기반으로 MapperImpl 구현체를 컴파일 시 자동 생성합니다.<br/>
그런데 Entity나 DTO 또는 Mapper에 변경이 생긴 후 MapperImpl이 정삭적으로 다시 생성되지 않아 애플리케이션 실행이 실패하는 경우가 간헐적으로 발생했습니다.<br/>
이에 해당 문제 상황과 해결 방법을 기록합니다.

<br/><br/>

## 문제 상황

프로젝트를 실행시키려는데 다음과 같은 에러 메시지가 출력되며 서버 실행이 중단됩니다.

```
org.springframework.beans.factory.UnsatisfiedDependencyException: 
Error creating bean with name 'chompessorController': 
Unsatisfied dependency expressed through field 'chompService': 
Error creating bean with name 'chompService' defined in file [...ChompService.class]: 
Unsatisfied dependency expressed through constructor parameter 0: 
Error creating bean with name 'chompMapperImpl': Lookup method resolution failed
```

주로 다음과 같은 상황에서 발생했습니다.

* @Mapper에 새 매핑 메서드가 추가되어 MapperImpl에 빨간줄이 뜬 경우
* Entity 또는 DTO 필드명이 변경되어 MppaerImpl에 빨간줄이 뜬 경우
* build/generated/sources/annotationProcessor/java/main 폴더가 없는 경우

<br/><br/>

## 문제 해결

### 1. MapperImpl 폴더기 있는 경우

이는 Eclipse가 해당 경로를 소스 폴더로 인식하지 못했거나 Exclude 처리된 경우입니다. 이 경우 수동으로 소스 폴더를 등록해줘야 합니다.

#### 1. Exclude 확인

* 프로젝트 우클릭 > Properties > Java Build Path > Source를 선택합니다.
* build/generated/... 경로가 Excluded 되어 있다면 삭제합니다.

#### 2. 소스 폴더 추가

* 프로젝트 우클릭 > Properties > Java Build Path > Source를 선택합니다.
* Add Folder... > build/generated/sources/annotationProcessor/java/main 체크 > OK를 클릭합니다.

#### 3. MapperImpl 생성 위치 새로고침

```bash
build/generated/sources/annotationProcessor/java/main
``` 

<br/></br>

### 2. MapperImpl 폴더가 있는 경우

#### 1. 프로젝트 루트 경로로 이동

```bash
cd /Users/chungharim/Documents/FullStack/BackEnd/02WorkSpaces/FinalProject/zipmin
```

#### 2. Gradle 빌드 클린 수행

```bash
./gradlew clean build -x test
```

#### 3. 프로젝트 설정 반영

```bash
./gradlew eclipse
```

#### 4. MapperImpl 생성 위치 새로고침

```bash
build/generated/sources/annotationProcessor/java/main
```

