Modify runelite-client's pom.xml to add the following lines in the client-patch dependency for the local client-patch:

```xml
    <scope>system</scope>
    <systemPath>${project.basedir}/client-patch-1.4.5-SNAPSHOT.jar</systemPath>
```