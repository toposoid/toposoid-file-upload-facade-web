# toposoid-file-upload-facade-web
This is a WEB API that works as a microservice within the Toposoid project.
Toposoid is a knowledge base construction platform.(see [Toposoid　Root Project](https://github.com/toposoid/toposoid.git))
This microservice provides functionality for uploading all content to Toposoid.

[[![Test And Build](https://github.com/toposoid/toposoid-file-upload-facade-web/actions/workflows/action-main.yml/badge.svg)](https://github.com/toposoid/toposoid-file-upload-facade-web/actions/workflows/action-main.yml)


## Dependency in toposoid Project

## Requirements
* Docker version 29.4.x, or later
* docker-compose version 5.1.x

## Recommended Environment For Standalone
* Required: at least 2.8G of HDD(Docker Image Size)

## Setup For Standalone
```bssh
docker compose up
```
The first startup takes a long time until docker pull finishes.
## Usage
- Execute the following on the Docker host.
```bash
#IMAGE
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-file-upload-facade-web/ {print $1}') bash -c "cd /app/toposoid-file-upload-facade-web && ./get_test_token.sh") && curl -X POST -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -F "uploadfile=@./testdata/IMG_TEST.jpg" -F "featureType=1"   -F "url="  http://localhost:9024/upload

#TABLE
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-file-upload-facade-web/ {print $1}') bash -c "cd /app/toposoid-file-upload-facade-web && ./get_test_token.sh") && curl -X POST -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -F "uploadfile=@./testdata/TABLE_TEST.xlsx" -F "featureType=2"   -F "url="  http://localhost:9024/upload

#DOCUMENT
TOKEN=$(docker exec -it $(docker ps --format '{{.ID}}\t{{.Image}}' | awk '$2 ~ /toposoid-file-upload-facade-web/ {print $1}') bash -c "cd /app/toposoid-file-upload-facade-web && ./get_test_token.sh") && curl -X POST -H 'X_TOPOSOID_TRANSVERSAL_STATE: {"userId":"ossuser", "username":"guest", "roleId":0, "csrfToken":"'$TOKEN'"}' -F "uploadfile=@./testdata/PDF_TEST.xlsx" -F "featureType=5"   -F "url="  http://localhost:9024/upload

```
## Output
- IMAGE
```json
{
  "id": "01a2984f-542c-7748-b567-25656e75a913",
  "url": "http://toposoid-contents-admin-web:9012/contents/temporaryUse/01a2984f-542c-7748-b567-25656e75a913.jpg",
  "status": 1
}
```
- TABLE
```json
{
  "id": "01a2985f-0d86-7b94-b9c8-2fec7223c343",
  "url": "http://toposoid-contents-admin-web:9012/contents/temporaryUse/01a2985f-0d86-7b94-b9c8-2fec7223c343.xlsx",
  "status": 1
}
```
- DOCUMENT
```json
{
  "id": "01a29860-102a-7c25-9c11-4c3c482b0ea2",
  "url": "http://toposoid-contents-admin-web:9012/contents/temporaryUse/01a29860-102a-7c25-9c11-4c3c482b0ea2.pdf",
  "status": 1
}
```

## Note
* This microservice uses 9024 as the default port.

## License
This program is offered under a commercial and under the AGPL license.
For commercial licensing, contact us at https://toposoid.com/contact.  
For AGPL licensing, see below.

AGPL licensing:
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Author
* Makoto Kubodera([Linked Ideal LLC.](https://linked-ideal.com/))

Thank you!

