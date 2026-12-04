# s141-api



## Stack
- Langage : ${{ values.language }}
- CI/CD : Tekton → Harbor → ArgoCD
- Plateforme : DxP

## Démarrage rapide
```bash
# Cloner le repo
git clone <repo-url>
cd s141-api

# Lancer en local
docker build -t s141-api .
docker run -p 8080:8080 s141-api
essai App
```
