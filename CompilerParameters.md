Reactive Wizard makes use of a compiler option available since Java 8 called ”-parameters” which gives us more insight when using reflection on method arguments.

There are two places you might need to add this if you are having issues:

## Maven pom.xml
```xml
<plugin>
	<groupId>org.apache.maven.plugins</groupId>
	<artifactId>maven-compiler-plugin</artifactId>
	<version>3.7</version>
	<configuration>
		<source>1.8</source>
		<target>1.8</target>
		<compilerArgument>-parameters</compilerArgument>
	</configuration>
</plugin>
```

## Your IDE
### IntelliJ
[[images/compilerparameters.png]]


Further reading about -parameters: 
https://docs.oracle.com/javase/tutorial/reflect/member/methodparameterreflection.html
