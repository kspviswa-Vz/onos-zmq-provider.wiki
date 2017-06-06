### Cloning source

`git clone https://github.com/kspviswa-Vz/myapps.git`

### Grabbing `maven `dependencies
```
build:~$ cd; mkdir Downloads Applications
build:~$ cd Downloads
build:~$ wget http://archive.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
build:~$ tar -zxvf apache-maven-3.3.9-bin.tar.gz -C ../Applications/
```
Note : Add `mvn` to `$PATH` variable.

### Building

`kspviswa@onos:~/zeromqprovider$ mvn clean install`

### Installing application into ONOS

```
kspviswa@onos:~/zeromqprovider$ onos-app localhost install target/zeromqprovider-1.0-SNAPSHOT.oar
{"name":"com.vz.onosproject.zeromqprovider","id":85,"version":"1.0.SNAPSHOT","category":"Providers","description":"ONOS OSGi bundle archetype.","readme":"ONOS OSGi bundle archetype.","origin":"Verizon.","url":"http://onosproject.org","featuresRepo":"mvn:com.vz.onosproject/zeromqprovider/1.0-SNAPSHOT/xml/features","state":"INSTALLED","features":["zeromqprovider"],"permissions":[],"requiredApps":[]}
kspviswa@onos:~/zeromqprovider$
```
Note : Execute this command under apps root path. i.e Eg `\home\kspviswa\myapps\zeromqprovider`