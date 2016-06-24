## Maven and Gradle

Maven里面有gdxAI. 最简单的方法就是加maven依赖 [Maven](http://maven.apache.org/) 或 [Gradle](http://www.gradle.org/) . 有2个版本.

* **Official**: 完整测试过, 周期发布的稳定版. 戳: https://oss.sonatype.org/content/repositories/releases
* **Snapshots**: 隔夜编译生成, 可能会挂. 戳: https://oss.sonatype.org/content/repositories/snapshots

### Maven

首先加 repository 到 `pom.xml` 文件. 改URL到 releases 或 snapshots.
```xml
	<repositories>
		<repository>
			<id>sonatype</id>
			<name>Sonatype</name>
			<url>https://oss.sonatype.org/content/repositories/releases</url>
		</repository>
	</repositories>
```
然后加 gdxAI 依赖.
```xml
	<dependency>
		<groupId>com.badlogicgames.gdx</groupId>
		<artifactId>gdx-ai</artifactId>
		<version>1.7.0</version>
	</dependency>
```
### Gradle

加 Maven 库到 `gradle.build` 文件.
```groovy
    repositories {
        maven { url "https://oss.sonatype.org/content/repositories/snapshots/" }
        maven { url "https://oss.sonatype.org/content/repositories/releases/" }
    }
```
加依赖到 `dependencies` 子项.
```groovy
    dependencies {
        compile "com.badlogicgames.gdx:gdx-ai:1.7.0"
    }
```
## 从代码编译

如果你要最新的版本或者要改它的代码, 就从代码开始编译. 跟着下面做.

1. 装 [Gradle](http://www.gradle.org/downloads)
2. 抓 `git clone https://github.com/libgdx/gdx-ai.git`
3. 导入 `gdx-ai` 和 `tests` 项目到你的 IDE. 用命令行导入和可以.
4. 现在你有2个选择:
  * 跑 `uploadArchives` 生成3个 jar 包: bytecode, sources and javadocs. 他们会在你的本地 Maven 库.
  * 加 `gdx-ai` 项目作为你的项目的依赖.

## 在 Libgdx 项目中使用 gdxAI

如果你已经有一个 Libgdx 项目并且你要用 gdxAI，你就要像前面讲的一样加库到 `gradle.build` 文件. 另外你还要像下面一样加依赖.
```groovy
	project(":core") {
		dependencies {
			compile "com.badlogicgames.gdx:gdx-ai:1.7.0"
		}
	}

	project(":android") {
		dependencies {
			compile "com.badlogicgames.gdx:gdx-ai:1.7.0"
		}
	}

	project(":html") {
		dependencies {
			compile "com.badlogicgames.gdx:gdx-ai:1.7.0:sources"
		}
	}
```
还要在 GdxDefinition.gwt.xml 和 GdxDefinitionSuperdev.gwt.xml 加:
```
    <inherits name='com.badlogic.gdx.ai' />
```