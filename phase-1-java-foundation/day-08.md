# Day 08 — Maven 4 Deep Dive

> 🎯 **Mục tiêu**: Hiểu Maven 4 sâu (POM, lifecycle, dependencies, plugins, multi-module). Debug được build issues.

⏱️ **Time budget**: 4-5 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Tại sao Maven 4?

Maven 4 (released 2024-2025) cải tiến lớn so với Maven 3:
- **Faster**: Build parallelism tốt hơn
- **POM 4.1.0**: Mới hơn, support `<subproject>` thay `<modules>` (clearer naming)
- **Maven Daemon (mvnd)**: Background process, build incremental nhanh hơn 5-10x
- **Lifecycle improvements**: Phase mới như `verify-no-fork`
- **Build extensions**: Easier custom logic
- **Better error messages**

### 2. POM cơ bản

`pom.xml` = "Project Object Model" — declarative config cho project.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0">
    <modelVersion>4.1.0</modelVersion>
    
    <groupId>vn.mentoring</groupId>
    <artifactId>my-app</artifactId>
    <version>0.1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <properties>
        <java.version>25</java.version>
        <maven.compiler.source>25</maven.compiler.source>
        <maven.compiler.target>25</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <version>4.0.5</version>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### 3. Coordinates (GAV+P)

Mỗi artifact identified bởi:
- `groupId` — organization (e.g., `org.springframework.boot`)
- `artifactId` — project name
- `version` — semver hoặc `-SNAPSHOT`
- `packaging` — `jar`, `war`, `pom`, `ear` (default: jar)

### 4. Dependency scopes

| Scope | Compile | Test | Runtime | Pkg |
|---|---|---|---|---|
| `compile` (default) | ✅ | ✅ | ✅ | ✅ |
| `provided` (e.g., servlet API) | ✅ | ✅ | ❌ | ❌ |
| `runtime` (e.g., DB driver) | ❌ | ✅ | ✅ | ✅ |
| `test` (e.g., JUnit) | ❌ | ✅ | ❌ | ❌ |
| `system` | ✅ | ✅ | ❌ | ❌ |
| `import` (BOM) | — | — | — | — |

### 5. Dependency management

#### Vấn đề: version conflict

Project A depend B@1.0 và C. C transitively depend B@2.0. Maven dùng version nào?

→ Maven dùng **nearest wins** rule. Có thể không phải version bạn muốn.

#### Solution: `<dependencyManagement>`

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.apache.commons</groupId>
            <artifactId>commons-lang3</artifactId>
            <version>3.14.0</version>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <!-- không cần version, dùng từ dependencyManagement -->
    <dependency>
        <groupId>org.apache.commons</groupId>
        <artifactId>commons-lang3</artifactId>
    </dependency>
</dependencies>
```

#### BOM (Bill of Materials)

Spring Boot có BOM khổng lồ với versions tested compatible:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>4.0.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

→ Có thể add Spring deps không cần version.

### 6. Lifecycle, Phase, Goal

**3 built-in lifecycles**:
- `clean`: cleanup
- `default` (build): main lifecycle
- `site`: documentation

**Default lifecycle phases** (chạy sequential):
```
validate → compile → test-compile → test → package → 
verify → install → deploy
```

`mvn install` → chạy validate, compile, test, package, verify, install.

**Plugin goal**: Specific task (e.g., `compiler:compile`, `surefire:test`).

`mvn spring-boot:run` → run goal `run` của plugin `spring-boot`.

### 7. Common commands

```bash
mvn clean install              # full build
mvn clean install -DskipTests  # skip test
mvn test -Dtest=UserServiceTest # run specific test
mvn dependency:tree            # show deps
mvn dependency:analyze         # find unused/missing
mvn versions:display-dependency-updates  # check newer versions
mvn versions:set -DnewVersion=1.0.0      # change version
mvn help:effective-pom         # show resolved POM
mvn site                       # generate site (with reports)
mvn -X clean install           # debug mode
mvn -T 1C clean install        # parallel build (1 thread per CPU core)
```

### 8. Maven Daemon (mvnd)

```bash
sdk install mvnd

# Use just like mvn
mvnd clean install
mvnd spring-boot:run

# Status
mvnd --status

# Stop
mvnd --stop
```

→ Build cùng project lần thứ 2 nhanh gấp 5-10x.

### 9. Multi-module project

```
my-project/
├── pom.xml          (parent / aggregator)
├── core/
│   ├── pom.xml      (module)
│   └── src/...
├── api/
│   ├── pom.xml
│   └── src/...
└── web/
    ├── pom.xml
    └── src/...
```

**Parent POM**:
```xml
<project>
    <modelVersion>4.1.0</modelVersion>
    <groupId>vn.mentoring</groupId>
    <artifactId>my-project</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>
    
    <subprojects>  <!-- Maven 4.1+; legacy: <modules> -->
        <subproject>core</subproject>
        <subproject>api</subproject>
        <subproject>web</subproject>
    </subprojects>
    
    <dependencyManagement>
        <!-- shared dep versions -->
    </dependencyManagement>
    
    <build>
        <pluginManagement>
            <!-- shared plugin configs -->
        </pluginManagement>
    </build>
</project>
```

**Module POM** (e.g., `core/pom.xml`):
```xml
<project>
    <modelVersion>4.1.0</modelVersion>
    <parent>
        <groupId>vn.mentoring</groupId>
        <artifactId>my-project</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>
    <artifactId>core</artifactId>
    <!-- module-specific deps -->
</project>
```

### 10. Important plugins

| Plugin | Purpose |
|---|---|
| `maven-compiler-plugin` | Compile Java |
| `maven-surefire-plugin` | Unit tests |
| `maven-failsafe-plugin` | Integration tests |
| `maven-jar-plugin` | Build jar |
| `maven-shade-plugin` | Uber jar |
| `spring-boot-maven-plugin` | Spring Boot specific |
| `jacoco-maven-plugin` | Code coverage |
| `maven-enforcer-plugin` | Enforce rules (Java version, banned deps) |
| `versions-maven-plugin` | Manage versions |
| `flatten-maven-plugin` | Resolve POM (CI/release) |

### 11. Profiles

```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation>
            <activeByDefault>true</activeByDefault>
        </activation>
        <properties>
            <env>dev</env>
        </properties>
    </profile>
    <profile>
        <id>prod</id>
        <activation>
            <property>
                <name>env</name>
                <value>prod</value>
            </property>
        </activation>
        <build>
            <plugins>
                <!-- prod-only plugins -->
            </plugins>
        </build>
    </profile>
</profiles>
```

```bash
mvn package -P prod
mvn package -Denv=prod
```

---

## 🧪 Code-along (60 min)

### Build multi-module project

```bash
mkdir ~/dev/playground/day08/multi-module && cd $_

# Parent
cat > pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0">
    <modelVersion>4.1.0</modelVersion>
    <groupId>vn.mentoring</groupId>
    <artifactId>multi-module</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <properties>
        <maven.compiler.source>25</maven.compiler.source>
        <maven.compiler.target>25</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.11.0</junit.version>
        <assertj.version>3.26.0</assertj.version>
    </properties>

    <modules>
        <module>core</module>
        <module>api</module>
    </modules>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit.jupiter</groupId>
                <artifactId>junit-jupiter</artifactId>
                <version>${junit.version}</version>
                <scope>test</scope>
            </dependency>
            <dependency>
                <groupId>org.assertj</groupId>
                <artifactId>assertj-core</artifactId>
                <version>${assertj.version}</version>
                <scope>test</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <build>
        <pluginManagement>
            <plugins>
                <plugin>
                    <artifactId>maven-compiler-plugin</artifactId>
                    <version>3.13.0</version>
                </plugin>
                <plugin>
                    <artifactId>maven-surefire-plugin</artifactId>
                    <version>3.5.0</version>
                </plugin>
            </plugins>
        </pluginManagement>
    </build>
</project>
EOF

# Core module
mkdir -p core/src/main/java/vn/mentoring/core
mkdir -p core/src/test/java/vn/mentoring/core

cat > core/pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0">
    <modelVersion>4.1.0</modelVersion>
    <parent>
        <groupId>vn.mentoring</groupId>
        <artifactId>multi-module</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>
    <artifactId>core</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.assertj</groupId>
            <artifactId>assertj-core</artifactId>
        </dependency>
    </dependencies>
</project>
EOF

cat > core/src/main/java/vn/mentoring/core/Greeter.java << 'EOF'
package vn.mentoring.core;
public class Greeter {
    public String greet(String name) {
        return "Hello, " + (name == null || name.isBlank() ? "World" : name) + "!";
    }
}
EOF

cat > core/src/test/java/vn/mentoring/core/GreeterTest.java << 'EOF'
package vn.mentoring.core;
import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.*;

class GreeterTest {
    @Test void greetsWithName() {
        assertThat(new Greeter().greet("Alice")).isEqualTo("Hello, Alice!");
    }
    @Test void defaultsForNull() {
        assertThat(new Greeter().greet(null)).isEqualTo("Hello, World!");
    }
}
EOF

# API module - depends on core
mkdir -p api/src/main/java/vn/mentoring/api

cat > api/pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.1.0">
    <modelVersion>4.1.0</modelVersion>
    <parent>
        <groupId>vn.mentoring</groupId>
        <artifactId>multi-module</artifactId>
        <version>1.0.0-SNAPSHOT</version>
    </parent>
    <artifactId>api</artifactId>

    <dependencies>
        <dependency>
            <groupId>vn.mentoring</groupId>
            <artifactId>core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
        </dependency>
    </dependencies>
</project>
EOF

cat > api/src/main/java/vn/mentoring/api/Main.java << 'EOF'
package vn.mentoring.api;
import vn.mentoring.core.Greeter;
public class Main {
    public static void main(String[] args) {
        System.out.println(new Greeter().greet(args.length > 0 ? args[0] : null));
    }
}
EOF
```

Build:
```bash
mvn clean install
mvn -pl api exec:java -Dexec.mainClass="vn.mentoring.api.Main" -Dexec.args="Maven4"
```

---

## 🟢 Bài tập cơ bản (45 min)

### Bài 8.1 — Dependency tree analysis
Trong project Spring Boot Day 1, chạy:
```bash
mvn dependency:tree
mvn dependency:tree -Dverbose -Dincludes=org.slf4j
mvn dependency:analyze
```

Trả lời:
1. Spring Boot Web pull bao nhiêu transitive dependencies?
2. Có conflict version nào không?
3. Có dependencies nào marked "unused" hoặc "undeclared"?
4. SLF4J version nào đang được dùng?

### Bài 8.2 — Add dependency từ Maven Central
Search trên https://central.sonatype.com cho `caffeine` (in-memory cache).

Add vào project:
```xml
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
    <version>3.1.8</version>
</dependency>
```

Code dùng:
```java
import com.github.benmanes.caffeine.cache.*;
Cache<String, String> cache = Caffeine.newBuilder()
    .maximumSize(100)
    .expireAfterWrite(Duration.ofMinutes(5))
    .build();
cache.put("key1", "value1");
System.out.println(cache.getIfPresent("key1"));
```

### Bài 8.3 — Profiles
Tạo 3 profiles: `dev`, `staging`, `prod`. Mỗi profile có property khác nhau:
```xml
<properties>
    <api.url>...</api.url>
</properties>
```

Tạo class read property qua resource filtering. Build với từng profile và verify.

```bash
mvn package -P dev
mvn package -P staging
mvn package -P prod
```

---

## 🟡 Bài tập trung bình (60 min)

### Bài 8.4 — Setup JaCoCo + enforcer

Add to multi-module parent POM:

**JaCoCo** for coverage:
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.12</version>
    <executions>
        <execution>
            <goals><goal>prepare-agent</goal></goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals><goal>report</goal></goals>
        </execution>
        <execution>
            <id>check</id>
            <goals><goal>check</goal></goals>
            <configuration>
                <rules>
                    <rule>
                        <element>BUNDLE</element>
                        <limits>
                            <limit>
                                <counter>LINE</counter>
                                <value>COVEREDRATIO</value>
                                <minimum>0.70</minimum>
                            </limit>
                        </limits>
                    </rule>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

**Enforcer** for rules:
```xml
<plugin>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.5.0</version>
    <executions>
        <execution>
            <id>enforce</id>
            <goals><goal>enforce</goal></goals>
            <configuration>
                <rules>
                    <requireMavenVersion>
                        <version>4.0.0</version>
                    </requireMavenVersion>
                    <requireJavaVersion>
                        <version>25</version>
                    </requireJavaVersion>
                    <bannedDependencies>
                        <excludes>
                            <exclude>commons-logging:commons-logging</exclude>
                            <exclude>log4j:log4j</exclude>
                        </excludes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Verify:
```bash
mvn verify
# Coverage report ở target/site/jacoco/index.html
```

### Bài 8.5 — Build executable uber-jar

Trong `api` module, dùng `maven-shade-plugin`:

```xml
<plugin>
    <artifactId>maven-shade-plugin</artifactId>
    <version>3.6.0</version>
    <executions>
        <execution>
            <phase>package</phase>
            <goals><goal>shade</goal></goals>
            <configuration>
                <createDependencyReducedPom>false</createDependencyReducedPom>
                <transformers>
                    <transformer implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
                        <mainClass>vn.mentoring.api.Main</mainClass>
                    </transformer>
                </transformers>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Build và run:
```bash
mvn -pl api -am clean package
java -jar api/target/api-1.0.0-SNAPSHOT.jar Maven4
```

---

## 🔴 Bài tập nâng cao (90 min)

### Bài 8.6 — Custom Maven plugin (mini)

Maven plugins là Mojo (Maven plain Old Java Object). Tạo simple plugin in ra greeting:

1. Tạo project `hello-maven-plugin` với `packaging: maven-plugin`
2. Implement `HelloMojo extends AbstractMojo`
3. Goal: `say-hello` với param `name`
4. Install plugin local: `mvn install`
5. Sử dụng từ project khác:
```bash
mvn vn.mentoring:hello-maven-plugin:1.0.0:say-hello -Dname=Mentee
```

> 📚 Reference: [Maven Plugin Development Guide](https://maven.apache.org/guides/plugin/guide-java-plugin-development.html)

---

## 🤖 AI Pair Programming Task

**Task**: Audit + cleanup POM của project có sẵn.

Lấy 1 Spring Boot project hiện có (Day 1 project hoặc clone petclinic).

Yêu cầu Claude Code:
```
> Audit pom.xml của project này:
> 
> 1. List tất cả dependencies, group theo (compile/test/runtime)
> 2. Identify dependencies có thể outdated (so với 2026 latest)
> 3. Identify dependencies unused (qua dependency:analyze)
> 4. Suggest cải thiện:
>    - Move common config lên parent (nếu multi-module)
>    - Extract version vào properties
>    - Add enforcer rules cho banned deps
>    - Add JaCoCo nếu chưa có
> 5. Kiểm tra security: có CVE nào trong deps không? (qua dependency-check plugin)
> 
> Output: report markdown với recommendations cụ thể.
> KHÔNG sửa file ngay — chỉ recommend.
```

---

## ✅ Self-check

- [ ] Đọc hiểu pom.xml structure
- [ ] Hiểu dependency scopes (compile, test, runtime, provided)
- [ ] Resolve được dependency conflict bằng dependencyManagement
- [ ] Build được multi-module project
- [ ] Setup JaCoCo + enforcer
- [ ] Maven Daemon (mvnd) cài và dùng được
- [ ] Build uber-jar với shade plugin
- [ ] Hiểu Maven phases vs goals

---

## 📎 References
- [Maven 4 docs](https://maven.apache.org/maven-4)
- [POM Reference](https://maven.apache.org/pom.html)
- [Maven Daemon](https://github.com/apache/maven-mvnd)
- [Common Maven anti-patterns](https://www.baeldung.com/maven-issues)

## 📝 Daily Journal
1. Lệnh Maven nào trước giờ bạn không biết?
2. Vấn đề nào với version conflict bạn đã gặp trong thực tế?
3. Tại sao cần tách dependencyManagement vs dependencies?

---
**Tomorrow**: Day 9 — JUnit 5 + AssertJ + Mockito.
