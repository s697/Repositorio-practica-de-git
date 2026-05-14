![Logo](video.png)
# CONFIGURACIÓN INICIAL

git --version

git config --global user.name "TuNombre"

git config --global user.email "tuemail@example.com"

git config --list


# INICIALIZAR REPOSITORIO

git init

git clone URL_DEL_REPOSITORIO


# VER ESTADO DEL REPOSITORIO

git status

git log

git log --oneline

git diff


# AGREGAR ARCHIVOS AL STAGE

git add archivo.txt

git add .

git restore --staged archivo.txt


# CREAR COMMITS

git commit -m "Mensaje del commit"

git commit --amend -m "Nuevo mensaje"


# MANEJO DE RAMAS

git branch

git branch nombre-rama

git checkout nombre-rama

git checkout -b nombre-rama

git switch nombre-rama

git switch -c nombre-rama

git merge nombre-rama

git branch -d nombre-rama

git branch -D nombre-rama


# NAVEGAR ENTRE COMMITS

git checkout ID_COMMIT

git reset --hard ID_COMMIT

git revert ID_COMMIT


# TAGS

git tag

git tag v1.0

git checkout v1.0


# GIT STASH

git stash

git stash list

git stash apply

git stash pop


# GITIGNORE

touch .gitignore


# REPOSITORIOS REMOTOS

git remote add origin URL_DEL_REPOSITORIO

git remote -v

git remote remove origin


# SUBIR CAMBIOS A GITHUB

git push origin main

git push -u origin main

git push origin nombre-rama


# OBTENER CAMBIOS

git pull origin main

git fetch origin


# CLONAR REPOSITORIO

git clone URL_DEL_REPOSITORIO


# FORKS Y PULL REQUESTS

git fork

git checkout -b nueva-funcion

git push origin nueva-funcion


# SINCRONIZAR FORK

git remote add upstream URL_ORIGINAL

git fetch upstream

git merge upstream/main


# ELIMINAR ARCHIVOS

git rm archivo.txt

git restore archivo.txt


# RECUPERAR CAMBIOS

git restore .

git reset --hard

git clean -fd


# COMANDOS AVANZADOS

git cherry-pick ID_COMMIT

git rebase main

git rebase --continue

git rebase --abort


# SSH CON GITHUB

ssh-keygen -t ed25519 -C "tuemail@example.com"

eval "$(ssh-agent -s)"

ssh-add ~/.ssh/id_ed25519

cat ~/.ssh/id_ed25519.pub

ssh -T git@github.com


# GITHUB PAGES

git checkout -b gh-pages

git push origin gh-pages


# GITHUB ACTIONS

mkdir -p .github/workflows


# ALIAS ÚTILES

git config --global alias.s status

git config --global alias.c commit

git config --global alias.l "log --oneline --graph --all"


# FLUJO BÁSICO COMPLETO

git init

git add .

git commit -m "Primer commit"

git branch -M main

git remote add origin URL_DEL_REPOSITORIO

git push -u origin main