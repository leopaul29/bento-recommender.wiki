
# ⚓Usefull Links

* https://mapstruct.org/documentation/stable/reference/html/index.html#mapping-composition
* https://www.baeldung.com/
* https://medium.com/javarevisited/how-i-finally-understood-docker-and-kubernetes-5debb13cacfe

# Design & Architecture
## Mapper and architecture links

* https://medium.com/@anusha.gundeti2298/understanding-packages-in-a-spring-boot-application-mapper-dto-controller-repository-service-3668285fe09b
* https://www.geeksforgeeks.org/java/spring-boot-map-entity-to-dto-using-modelmapper/

# Editing Errors encountered
## Make Lombok works with Mapstruct
Add lombok-mapstruct-binding in `plugin` of the pom.xml.

* https://www.baeldung.com/java-mapstruct-lombok#2-annotation-processors
* https://www.javaguides.net/2025/01/how-to-fix-lombok-issues-in-intellij.html

```
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>
            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.6.3</version>
            </path>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.32</version>
            </path>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok-mapstruct-binding</artifactId>
                <version>0.2.0</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>```

