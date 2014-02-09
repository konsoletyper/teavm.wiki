There is another tool that allows to run JVM bytecode over JS called 
[Bck2brwsr](http://wiki.apidesign.org/wiki/Bck2Brwsr).
It is the closest competitor of TeaVM, since it produces JS from JVM bytecode too.
[Doppio](https://github.com/int3/doppio) uses bytecode interpretation
and [GWT](http://www.gwtproject.org/) takes Java sources.

Let's compare TeaVM and Bck2Brwsr.

# Performance

We take a benchmark that is initially developed by Bck2Brwsr.
This benchmark measures matrix multiplication with [the following code](http://source.apidesign.org/hg/bck2brwsr/file/3ec3ae9699ef/benchmarks/matrix-multiplication/src/main/java/org/apidesign/benchmark/matrixmul/Matrix.java).
Bck2Brwsr does 10 thousands consecutive multiplications in its most loaded benchmark.
However, we repeat this test 100 times to give JavaScript engine a change
to optimize "hot" functions.

We use `teavm-maven-plugin` to build a static JavaScript file.
To run `main` method we just call `main()` from HTML page.

We use `bck2brwsr-maven-plugin` version 0.9-SNAPSHOT with the following configuration:
```xml
<executions>
  <execution>
    <id>bck2brwsr</id>
    <phase>process-classes</phase>
    <goals>
      <goal>j2js</goal>
      <!-- <goal>brwsr</goal> -->
    </goals>
  </execution>
</executions>
<configuration>
  <directory>target</directory>
  <startpage>index.xhtml</startpage>
  <javascript>target/bck2brwsr.js</javascript>
  <obfuscation>FULL</obfuscation>
</configuration>
<dependencies>
  <dependency>
    <groupId>org.apidesign.bck2brwsr</groupId>
    <artifactId>emul</artifactId>
    <version>0.9-SNAPSHOT</version>
    <classifier>rt</classifier>
  </dependency>
</dependencies>
```

In order to run the produced JavaScript, we use the following sequence:

```javascript
var vm = bck2brwsr();
vm.loadClass('org.teavm.samples.MatrixMultiplication').main__V_3Ljava_lang_String_2(null);
```

We run benchmark on laptop with Intel P6200 CPU with 2.13GHz clock frequency.

TeaVM takes **27 milliseconds** for each run, while Bck2Brwsr needs **1479 milliseconds**!