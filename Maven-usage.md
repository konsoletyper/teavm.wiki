## Build JavaScript files

This example compiles Java files into `.class` files and then produces
JavaScript file `target/javascript/classes.js`.
It also creates `target/javascript/index.html` file to simplify testing.

```xml
<project>
  ...
  <build>
    <plugins>
      <plugin>
        <groupId>org.teavm</groupId>
        <artifactId>teavm-maven-plugin</artifactId>
        <version>0.1</version>
        <dependencies>
          <dependency>
            <groupId>org.teavm</groupId>
            <artifactId>teavm-classlib</artifactId>
            <version>1.0</version>
          </dependency>
        </dependencies>
        <executions>
          <execution>
            <id>generate-javascript</id>
            <goals>
              <goal>build-javascript</goal>
            </goals>
            <phase>process-classes</phase>
            <configuration>
              <mainClass>fully.qualified.ClassName</mainClass>
              <mainPageIncluded>true</mainPageIncluded>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
  ...
</project>
```