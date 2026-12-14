# Identity_and_Access_Management
# SUASecLab IAM VM (Group 04)

## Status
- Keycloak runs in Docker on a Debian 13 VM
- Prototype generator: random W2, W3, W7, 5 employees, answer key

## How to run
sudo docker pull quay.io/keycloak/keycloak:latest
python3 generator.py
sudo docker run -d --name keycloak-test -p 8080:8080 -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin -v ~/keycloak-import:/opt/keycloak/data/import quay.io/keycloak/keycloak:latest start-dev --import-realm

## Problems found
- Docker Hub timed out; Keycloak image from quay.io works
- Imported users had no default role, so the account page failed; fixed with realmRoles
