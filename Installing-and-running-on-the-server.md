* auto-gen TOC:
{:toc}
❌
Folgend werden die speziellen Voraussetzungen und Tools genannt welche für die lokale Entwicklung benötigt werden.
## Voraussetzungen
### docker-compose
Damit die ganze Umgebung mit ihren Abhängigkeiten richtig gestartet werden kann, wird Docker und Docker Compose vorausgesetzt.

### Docker Registry
Damit die Container über Docker Compose geladen werden können müssen diese über eine Docker Registry/Repository Manager (z.B. JFrog Artifactory) bereitgestellt werden.
Beispielhaft wird im Folgenden gezeigt wie die Authentifizierung am Artifactory erfolgt:

``docker login https://viartifacts-docker.jfrog.io``

Unter Windows in der Git-Bash:

``winpty docker login https://viartifacts-docker.jfrog.io``

Anschließend werden die Artifactory Zugangsdaten abgefragt und für zukünftige Anfragen gespeichert.

### Festlegen der Microservices-Service-Versionen
In der Datei ```.env``` müssen die Versionen bzw. Tags für die eigenen Microservices angegeben werden, z.B.

```
USER_SERVICE_VERSION=master-19
FRONTEND_VERSION=develop-39
AGENCY_SERVICE_VERSION=master-7
MESSAGE_SERVICE_VERSION=master-15
MAIL_SERVICE_VERSION=master-12
```

## First start
* ❌[First Start](https://github.com/CaritasDeutschland/.github/wiki/First-start)
## Configuration
⚠️
## Starting/stopping the services
⚠️⚠️⚠️