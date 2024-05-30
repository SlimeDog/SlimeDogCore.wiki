<table border=1><tr><td>
<h2>🛑 End Of Life for SlimeDog resources</h2>

SlimeDog support for Minecraft plugins will reach end-of-life with releases for MC 1.21.0.

What we will do:
- SlimeDogCore and SlimeDog resources will be updated to support Paper and Spigot 1.20.6 and 1.21.0.
- SlimeDog Github repositories will be archived.
- This notice will be posted
  - on the `Overview` and `Documentation` pages of SlimeDog resources on SpigotMC.
  - in the `README` for SlimeDog repositories on Github.
  - on the `Home` page of SlimeDog wikis on Github. 
- SlimeDog resources will be removed from bStats.
- SlimeDog resources will be removed from Hangar, so that others may post resources with the same names.
- SlimeDog/AggressiveAnimals will be removed from Modrinth (no other SlimeDog resources were posted there).

Support for future Minecraft versions:
- Some SlimeDog resources &mdash; EntityCount and PluginVersions, for example &mdash; will likely work well into the future, but there are no guarantees.
- Other SlimeDog resources &mdash; AggressiveAnimals and pHD, for example &mdash; will likely not work on future MC versions without updates.
- All SlimeDog resources are open-source, released under GPL3 licenses.
- SlimeDog resources may be forked and updated to support future Minecraft versions, or for any other purpose permitted under GPL3 licensure.
</td></tr></table>

## SlimeDogCore
Core functionality for high-quality Minecraft resources produced by [SlimeDog](https://github.com/SlimeDog) and engineered by (mostly) [mart-r](https://github.com/mart-r).

You are welcome to use SlimeDogCore under the terms of the GPL3 license.

📜 See the [javadocs](https://github.com/SlimeDog/SlimeDogCore/releases) for the latest documentation.

♥️ Please give credit where due.

## Functionality
- configuration management
- localization (message) management; see [Formatting Codes](https://github.com/SlimeDog/SlimeDogCore/wiki/Formatting-Codes) for more information
  - legacy formatting
  - MiniMessage formatting (since 1.0.5)
- command management
  - options
  - tab-completion
- plugin reload
- task scheduler
- logging
- update-checker

## Resources known to incorporate SlimeDogCore
[SlimeDog/AggressiveAnimals](https://github.com/SlimeDog/AggressiveAnimals/) <br>
[SlimeDog/BiomeRemap](https://github.com/SlimeDog/BiomeRemap/) <br>
[SlimeDog/EntityCount](https://github.com/SlimeDog/EntityCount/) <br>
[SlimeDog/MobColors](https://github.com/SlimeDog/MobColors/) <br>
[SlimeDog/NetworkInterceptor](https://github.com/SlimeDog/NetworkInterceptor/) <br>
[SlimeDog/pHD](https://github.com/SlimeDog/pHD/) <br>
[SlimeDog/PluginVersions](https://github.com/SlimeDog/PluginVersions/) <br>

Let us know if you would like your project included in this list.

## How to incorporate SlimeDogCore into your plugin
Add to `pom.xml` sections
```
    <repositories>
        <repository>
            <id>jitpack.io</id> <!-- For automated building of SlimeDogCore-->
            <url>https://jitpack.io</url>
        </repository>
    </repositories>
    
    <dependencies>
        <dependency>
            <groupId>com.github.SlimeDog</groupId>
            <artifactId>SlimeDogCore</artifactId>
            <version>1.0.7</version>
            <scope>compile</scope>
        </dependency>
    </dependencies>
```
The dependency needs to be shaded into the plugin (included in its jar).
So the following is also needed under build -> plugins
```
    <plugin>
      <groupId>org.apache.maven.plugins</groupId>
      <artifactId>maven-shade-plugin</artifactId>
      <version>3.4.1</version>
      <configuration>
        <relocations>
            <relocation>
                <pattern>dev.ratas.slimedogcore</pattern>
                <shadedPattern>${project.groupId}.${project.artifactId}.core</shadedPattern>
            </relocation>
        </relocations>
      </configuration>
      <executions>
        <execution>
          <phase>package</phase>
          <goals>
            <goal>shade</goal>
          </goals>
        </execution>
      </executions>
    </plugin>
```
PS: It is strongly advised that the dependency be relocated so as to avoid conflicts with other plugins which may have a different version of SlimeDogCore included. One can notice that this is also done in the above example.
