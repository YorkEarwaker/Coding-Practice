# Java jva

Java development environment

## Notes

Objectives
* Dev setup for AGW project host machine local host
* other use cases? workshop lxd here too sandboxed envs? 

## Status
TODO
* <todo; consider, test which jvm installed by default if any, >

DONE

## Output

### Installing
* each installed version has it's own directory in `/usr/lib/jvm`
* e.g. /usr/lib/jvm/java-17-openjdk-amd64,
* symlinks /usr/bin/java and /user/bin/javac
```
sudo apt install openjdk-17-jdk
sudo apt install openjdk-21-jdk
sudo apt install openjdk-25-jdk
```

### Switching system default
* three options
* ensure both java and javac are updated at the same time to avoid difficulties

Interactive
```
sudo update-alternatives --config java
sudo update-alternatives --config javac   
```

Non interactive 
* scripting
* CI/CD
```
sudo update-alternatives --set java /usr/lib/jvm/java-21-openjdk-amd64/bin/java
sudo update-alternatives --set javac /usr/lib/jvm/java-21-openjdk-amd64/bin/javac   
```

Per session 
* in terminal 
* in project env script
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH="$JAVA_HOME/bin:$PATH"
java -version   # shows 17
```
