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

## First start
## Configuration
## Starting/stopping the services