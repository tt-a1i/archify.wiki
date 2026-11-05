## SLF4J 由什么决定实际使用的日志实现？

上游提交 `9783320b` 给 `LoggerFactory` 增加了按类名指定实现的路径，并新增一份测试。该历史提交读取的属性名是 `slf4j.binding`。这里核对的两版分别是它的父提交 `aa13da39` 和该提交本身。[上游差异](https://github.com/qos-ch/slf4j/commit/9783320b6c4411a0b120cad9e32cd9a981b1dac2)

### 五组运行对照

用 JDK 17 从各版本的 API、Simple 和 NOP 三个模块直接编译 51 个上游 Java 源文件，再加入一个读结果的小程序。两种提供者类始终在 classpath 中，一次只加入表里指定的服务描述文件。每项使用新的 JVM，分别核对 ServiceLoader 看到的提供者、LoggerFactory 选定的对象和公开方法返回的工厂。

| 放入 classpath 的描述文件 | 属性值 | 变更前实际选择 | 变更后实际选择 |
| --- | --- | --- | --- |
| NOP | 未设置 | NOP | NOP |
| NOP | Simple 实现的全限定类名 | NOP | Simple |
| NOP | `java.lang.String`，类型不符 | NOP | NOP |
| NOP | 不存在的类 | NOP | NOP |
| Simple | 未设置 | Simple | Simple |

变更后，显式类名能反射构造提供者时，代码初始化它并提前返回。类名无效时则回到服务发现。两组运行可以使用完全相同的编译产物和 NOP 描述文件，只靠一个系统属性改变实际对象。[选择与回退](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-api/src/main/java/org/slf4j/LoggerFactory.java#L181-L236) · [上游对错误类型的测试](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-api/src/test/java/org/slf4j/LoggerFactoryTest.java#L31-L55)

### Labs 能回答其中哪部分？

- 公开 Labs `bf0a29e7` 对两个完整源码目录分别捕获 259、260 个 Java 文件，输出 2,415、2,436 条导入或类型引用。后版能定位 `bind`（181–215 行）、`loadExplicitlySpecified`（217–236 行）和服务发现方法。两版各报告一份迁移文本样本解析失败，路径是 `slf4j-migrator/jcl/jclcontent.java`。
- `LoggerFactory`、Simple 和 NOP 提供者到 `SLF4JServiceProvider` 的三个显式导入，在两版都指到正确的接口文件。后版还捕获 8 份 `module-info.java`。Simple 的 `provides … with …` 产生两条静态类型记录，分别指向接口和实现。由此可以找到实现源码。[Simple 模块声明](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-simple/src/main/java9/module-info.java#L1-L4)
- 仓库有四份同名的 `META-INF/services/org.slf4j.spi.SLF4JServiceProvider` 描述文件，均在 Java 源文件清单之外。Java 调用记录为 0。要解释一次 classpath 运行，应同时查实际资源目录、系统属性和选择代码。上表采用普通 classpath；JPMS 模块路径和完整 Maven 构建需要各自的运行对照。[NOP 描述文件](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-nop/src/main/resources/META-INF/services/org.slf4j.spi.SLF4JServiceProvider) · [Simple 描述文件](https://github.com/qos-ch/slf4j/blob/9783320b6c4411a0b120cad9e32cd9a981b1dac2/slf4j-simple/src/main/resources/META-INF/services/org.slf4j.spi.SLF4JServiceProvider)

<details>
<summary>用 Git 与 JDK 17 复现十次独立运行</summary>

在 Unix shell 配好 `java` 和 `javac`，使用下面固定的两版。每行输出依次是服务描述中声明的提供者、实际选中的对象、公开工厂的类名。

```sh
set -eu
w=$(mktemp -d)
git init -q "$w/slf4j"
git -C "$w/slf4j" fetch -q --depth=2 https://github.com/qos-ch/slf4j.git 9783320b6c4411a0b120cad9e32cd9a981b1dac2
git -C "$w/slf4j" checkout -q --detach FETCH_HEAD
git -C "$w/slf4j" worktree add -q --detach "$w/parent" 'HEAD^'
cat > "$w/ProviderProbe.java" <<'JAVA'
package org.slf4j;

import java.util.ServiceLoader;
import org.slf4j.spi.SLF4JServiceProvider;

public final class ProviderProbe {
    public static void main(String[] args) {
        String installed = ServiceLoader.load(SLF4JServiceProvider.class).iterator().next().getClass().getName();
        String factory = LoggerFactory.getILoggerFactory().getClass().getName();
        String chosen = LoggerFactory.getProvider().getClass().getName();
        System.out.println(installed + "|" + chosen + "|" + factory);
    }
}
JAVA
for side in parent slf4j; do
  src="$w/$side"
  out="$w/classes-$side"
  mkdir "$out"
  (cd "$src"
   git ls-files 'slf4j-api/src/main/java/*.java' 'slf4j-simple/src/main/java/*.java' 'slf4j-nop/src/main/java/*.java' > "$w/sources"
   javac --release 8 -encoding UTF-8 -d "$out" @"$w/sources" "$w/ProviderProbe.java")
  run() {
    provider=$1
    shift
    java "$@" -cp "$out:$src/slf4j-$provider/src/main/resources" org.slf4j.ProviderProbe
  }
  echo "$side"
  run nop
  run nop -Dslf4j.binding=org.slf4j.simple.SimpleServiceProvider
  run nop -Dslf4j.binding=java.lang.String 2>"$w/$side-type.log"
  run nop -Dslf4j.binding=example.MissingProvider 2>"$w/$side-missing.log"
  run simple
done
```

</details>

[返回团队验证记录](https://github.com/tt-a1i/archify/wiki/Code-Analysis-Validation)
