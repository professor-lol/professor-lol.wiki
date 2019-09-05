# 스프링 부트 Gradle 멀티모듈 설정

### 프로젝트 구조

```
professorlol (root-project)
	|- professorlol-core
	|- professorlol-web
	|- professorlol-riot-api
	|- professorlol-crawling
```

롤선생 프로젝트의 구조입니다. Root 프로젝트인 professorlol 아래에 하위 프로젝트로 professorlol-core, web, riot-api, crawling 으로 구성 되어있으며 추후 개발이 진행됨에 따라 하위 프로젝트를 추가 할 수 있습니다.

------

### 최상위 프로젝트

![스크린샷 2019-09-02 16 17 45](https://user-images.githubusercontent.com/34976178/64364105-2eef3a80-d04d-11e9-834d-5aa91e7202a2.png)

#### setting.gradle

```java
rootProject.name = 'professorlol'

include 'professorlol-web'
include 'professorlol-riot-api'
include 'professorlol-core'
include 'professorlol-crawling'
```

최상위 프로젝트에 있는 setting.gralde입니다. 

rootProject.name에 최상위 프로젝트의 이름을 지정합니다.

다음으로 하위 프로젝트를 include합니다. include 우측에 하위 프로젝트의 이름을 작성하면 됩니다.



#### build.gradle (professorlol)

```java
buildscript {
    ext {
        springBootVersion = '2.1.6.RELEASE'
    }
    repositories {
        mavenCentral()
    }
    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:${springBootVersion}")
        classpath "io.spring.gradle:dependency-management-plugin:1.0.6.RELEASE"
    }
}

//전체 프로젝트에 적용될 설정
allprojects {

}

//모든 하위 프로젝트에 공통으로 적용될 설정
subprojects {
    group = 'com.ccs'
    version = '0.0.1-SNAPSHOT'

    apply plugin: 'java'
    apply plugin: 'io.spring.dependency-management'
    apply plugin: 'org.springframework.boot'

    sourceCompatibility = '1.8'

    repositories {
        mavenCentral()
    }
    dependencies {
        testCompile group: 'junit', name: 'junit', version: '4.12'
        compileOnly 'org.projectlombok:lombok'
        annotationProcessor 'org.projectlombok:lombok'
    }

    configurations {
        compileOnly {
            extendsFrom annotationProcessor
        }
    }
}

project(':professorlol-web') {   //application 모듈
    dependencies {
        compile project(':professorlol-riot-api')   // 독립 모듈
        compile project(':professorlol-core')       // 공통 모듈
    }
}
```

`allprojects{}` 는 최상위 프로젝트를 포함한 모든 프로젝트를 관리합니다.

`subprojects{}` 는 setting.gradle에 include된 모든 하위 프로젝트들을 관리합니다. 하위프로젝트에 필요한 plugin을 등록하고 하위프로젝트에서 공통적으로 사용하는 의존성을 등록합니다. 

`project() ` 는 프로젝트간 의존성을 정의합니다. professorlol-web 프로젝트는 professorlol-riot-api와 professorlol-core에 의존성을 가지고 있기에 추가합니다.

### 하위 프로젝트

![스크린샷 2019-09-06 00 16 50](https://user-images.githubusercontent.com/34976178/64364106-2f87d100-d04d-11e9-8f3c-0e4340706367.png)

하위 프로젝트는 src와 build.gradle 로 구성되어있습니다.

### build.gradle

```java
bootJar { enabled = false }
jar { enabled = true }

dependencies {
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    runtimeOnly 'com.h2database:h2'
    runtimeOnly 'mysql:mysql-connector-java'
    runtimeOnly "org.mariadb.jdbc:mariadb-java-client"
}
```

하위 프로젝트의 build.gradle에는 해당 프로젝트에서 필요한 의존성을 추가합니다.

professorlol-core의 경우 main 메소드가 존재하지않습니다. 따라서 프로젝트 빌드시 실패하게됩니다. 

`bootJar {enable = false} jar{enabled = true}`를 build.gradle에 추가하면 빌드에 성공합니다.



마지막으로 하위모듈 생성할 땐 spring initializer가 아닌 gradle로 생성합니다.

