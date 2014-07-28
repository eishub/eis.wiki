## Create a Jar File

You need to make a jar file of your project that can be loaded by the agent platform. 

### Step [...]: Create a Jar File

The EIS class loader that loads the environment interface on the agent platform side needs to know where it can find the main class that it should use to launch the interface. You can add this information to the project's pom file by adding the following section to the plugins section:

>		<plugin>
>			<groupId>org.apache.maven.plugins</groupId>
>			<artifactId>maven-jar-plugin</artifactId>
>			<configuration>
>				<archive>
>					<manifest>
>						<addClasspath>true</addClasspath>
>						<mainClass>eisinterface.helloworldinterface</mainClass>
>					</manifest>
>				</archive>
>			</configuration>
>		</plugin>

[Next](ShareYourEnvironment) [Outline](HowToGuide)