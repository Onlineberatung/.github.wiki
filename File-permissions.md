Bei einer Installation des Backends auf einem Server sollten bestimmte Dateiberechtigungen gesetzt werden, damit nicht jeder Benutzer z.B. auf die Konfigurationsdateien mit den Passwörter zugreifen darf.
Es wird davon ausgegangen, dass Docker als Benutzer ``root`` ausgeführt wird. In diesem Fall sollten den meisten Dateien nur die Rechte ``660 (rw- rw- ---)`` (Dateien) bzw. ``770 rwx rwx ---`` (Verzeichnisse) zugewiesen werden. Nur ein paar wenigen Dateien benötige erweiterte Rechte, da von Benutzern aus Docker-Containern auf diese zugegriffen wird.

Die Dateien mit den abweichenden Rechten können der Liste unten entnommen werden.

#### Rechte unter Linux rekursiv getrennt nach Dateien und Verzeichnissen

Die Standard-Rechte können über folgende Befehle gesetzt werden:

_Rechte für Verzeichnisse setzen:_
``find ❌online-beratung-backend -type d -exec chmod 770 {} +``

_Rechte für Dateien setzen:_
``find ❌online-beratung-backend -type f -exec chmod 660 {} +``

_Besitzer für alle Dateien setzen:_
``sudo chown -R root ❌online-beratung-backend``

_Gruppe für alle Dateien setzen:_
``sudo chgrp -R docker ❌online-beratung-backend``

### Gesamter Verzeichnisbaum mit Dateiberechtigungen (Production)

Vom System erzeuge Daten sind nicht aufgeführt.

```
_<ProjectRoot>_/:
drwx------ 2 root root 4096 Feb 28 10:14 Adminer
drwx------ 3 root root 4096 Feb 28 13:14 frontend
drwx------ 3 root root 4096 Feb 28 13:14 MailService
drwx------ 4 root root 4096 Feb 28 13:14 OpenLDAP
drwx------ 6 root root 4096 Feb 28 13:14 nginx
drwx------ 4 root root 4096 Mar  1 08:29 mongoDB
drwx------ 4 root root 4096 Mar  1 08:29 MariaDB
-rw------- 1 root root 6869 Mar  1 08:51 docker-compose.yml
drwx------ 3 root root 4096 Mar  1 10:58 UserService
drwx------ 3 root root 4096 Mar  1 10:58 AgencyService
drwx------ 2 root root 4096 Mar  1 10:59 Keycloak
drwx------ 3 root root 4096 Mar  1 11:48 Rocket.Chat
drwx------ 2 root root 4096 Mar  1 11:48 Nosqlclient
drwx------ 3 root root 4096 Mar  1 14:20 MessageService

_<ProjectRoot>_/Adminer:
-rw------- 1 root root 32 Feb 14 15:01 Adminer.env

_<ProjectRoot>_/frontend:
drwx------ 2 root root 4096 Feb 28 13:14 log

_<ProjectRoot>_/MailService:
-rw------- 1 root root  587 Feb 28 10:58 MailService.env
drwx------ 2 root root 4096 Feb 28 13:14 log

_<ProjectRoot>_/OpenLDAP:
-rw------- 1 root root    192 Feb 27 13:47 OpenLDAP.env
drwx------ 3  999 docker 4096 Mar  1 11:49 slapd.d
drwx------ 2 root root   4096 Mar  1 13:59 config

_<ProjectRoot>_/nginx:
drwx------ 2 root root 4096 Feb 28 10:14 conf
drwx------ 2 root root 4096 Feb 28 10:14 ssl
-rw------- 1 root root   44 Feb 28 12:49 nginx.env
drwx------ 2 root root 4096 Feb 28 13:14 www
drwx------ 2 root root 4096 Feb 28 13:14 log

_<ProjectRoot>_/nginx/conf:
-rw------- 1 root root  407 Feb 26 14:59 security-headers.conf
-rw------- 1 root root  409 Feb 27 13:34 ip-restrictions.conf
-rw------- 1 root root  724 Feb 27 13:36 server-ssl.conf
-rw------- 1 root root  177 Feb 27 13:36 server.conf
-rw------- 1 root root 5917 Feb 28 09:59 nginx.conf

_<ProjectRoot>_/nginx/ssl:
-rw------- 1 root root 1988 Feb 14 15:01 USERTrustRSAAddTrustCA.crt
-rw------- 1 root root 9358 Feb 14 15:01 STAR_caritas_de.pfx
-rw------- 1 root root 9962 Feb 14 15:01 star_caritas_de.pem
-rw------- 1 root root 3585 Feb 14 15:01 star_caritas_de.key
-rw------- 1 root root 3076 Feb 14 15:01 STAR_caritas_de.crt
-rw------- 1 root root 2210 Feb 14 15:01 SectigoRSAOrganizationValidationSecureServerCA.crt
-rw------- 1 root root 1546 Feb 14 15:01 AddTrustExternalCARoot.crt
-rw------- 1 root root  769 Feb 22 13:19 dhparam.pem

_<ProjectRoot>_/mongoDB:
-rw------- 1 root root  140 Feb 27 13:46 mongoDB.env
drwxr-xr-x 2 root root 4096 Mar  1 08:29 init-rocketchat-user.js
drwxr-xr-x 2 root root 4096 Mar  1 08:29 init-nosqlclient-user.js

_<ProjectRoot>_/MariaDB:
-rw------- 1 root root   26 Feb 27 13:44 MariaDB.env
drwx---r-- 2 root root 4096 Feb 28 13:36 config
drwxr-xr-x 2 root root 4096 Mar  1 08:29 init.sql

_<ProjectRoot>_/MariaDB/config:
-rwx---r-- 1 root root 42 Feb 28 13:36 config-file.cnf

_<ProjectRoot>_/UserService:
drwx------ 2 root root 4096 Mar  1 08:12 log
-rw------- 1 root root  822 Mar  1 10:58 UserService.env

_<ProjectRoot>_/AgencyService:
drwx------ 2 root root 4096 Mar  1 08:12 log
-rw------- 1 root root  140 Mar  1 10:58 AgencyService.env

_<ProjectRoot>_/Keycloak:
-rw------- 1 root root 368 Mar  1 10:59 Keycloak.env

_<ProjectRoot>_/Rocket.Chat:
drwx------ 2 root root 4096 Feb 28 13:14 avatar_uploads
-rw------- 1 root root  275 Mar  1 11:48 Rocket.Chat.env

_<ProjectRoot>_/Nosqlclient:
-rw------- 1 root root 217 Mar  1 11:48 Nosqlclient.env

_<ProjectRoot>_/MessageService:
drwx------ 2 root root 4096 Mar  1 08:12 log
-rw------- 1 root root  271 Mar  1 14:20 MessageService.env
```