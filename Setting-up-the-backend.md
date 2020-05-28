* auto-gen TOC:
{:toc}
❌
Folgend werden die speziellen Voraussetzungen und Tools genannt welche für die lokale Entwicklung benötigt werden.
## Voraussetzungen
### docker-compose
Damit die ganze Umgebung mit ihren Abhängigkeiten richtig gestartet werden kann, wird Docker und Docker Compose vorausgesetzt.

### Domainname
_**❌onlineberatung❌.local**_ muss auf die eigene IP-Adresse zeigen. Hier darf *nicht* die 127.0.0.1 verwendet werden, sondern die IP-Adresse, die dem Netzwerk-Adapter zugewiesen wurde (Einzustellen in der Betriebssystem hosts Datei, bei Windows *C:\Windows\System32\drivers\etc\hosts*).

### _optional_: Docker Registry
Damit die Container über Docker Compose geladen werden können müssen diese über eine Docker Registry/Repository Manager (z.B. JFrog Artifactory) bereitgestellt werden. Sollte kein solcher Dienst zur Verfügung stehen, können die Docker Images auch ❌[lokal gebaut](https://github.com/CaritasDeutschland/.github/wiki/Docker-Image-lokal-bauen-und-in-Docker-laden) werden.
Beispielhaft wird im Folgenden gezeigt wie die Authentifizierung am Artifactory erfolgt:

``docker login https://viartifacts-docker.jfrog.io``

Unter Windows in der Git-Bash:

``winpty docker login https://viartifacts-docker.jfrog.io``

Anschließend werden die Artifactory Zugangsdaten abgefragt und für zukünftige Anfragen gespeichert.

### IDE
Folgende Plugins sollte die IDE unterstützen und sollten daher installiert werden:
* Lombok
* Maven
* _optional_: Codestyle Checker für Google Java Code Style (https://github.com/google/styleguide)

Zudem sollte beim Compiler Compliance Level Version 1.8.0 (OpenJDK) gewählt werden.

### Festlegen der Microservices-Service-Versionen
In der Datei ```.env``` müssen die Versionen bzw. Tags für die eigenen Microservices angegeben werden, z.B.

```
USER_SERVICE_VERSION=master-19
FRONTEND_VERSION=develop-39
AGENCY_SERVICE_VERSION=master-7
MESSAGE_SERVICE_VERSION=master-15
MAIL_SERVICE_VERSION=master-12
```

Sollte keine Docker Registry verfügbar sein müssen die Services zuerst ❌[lokal gebaut](https://github.com/CaritasDeutschland/.github/wiki/Docker-Image-lokal-bauen-und-in-Docker-laden) werden und anschließend in der ```docker-compose.yml``` hinterlegt werden, z.B.

```
    userservice:
        image: cob/userservice:development
```
Andernfalls muss in der ```docker-compose.yml``` lediglich die ```<image_server_url>``` mit der URL zur Registry ersetzt werden, der Imagename wird dann durch die jeweiligen Variablen aus Datei ```.env``` ersetzt.

## First start
* ❌[First Start](https://github.com/CaritasDeutschland/.github/wiki/First-start)
## Configuration
⚠️
## Starting/stopping the services
⚠️
## Docker-Image lokal bauen
⚠️⚠️⚠️
