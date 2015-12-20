Chaque tache (commits et branches) est liée à une issue GitHub <br />
On travaille toujours sur une branche perso puis on merge sur:
- dev: pour les nouvelles fonctionnalités ou modification
- hotfix: pour corriger les problèmes urgents du master

### On créer une branche avec l'id de l'issue

Une issue = https://github.com/UlyseoCorp/Ulyseo/issues

git checkout origin dev <br />
git pull origin dev <br />
git branch 1-createIdentification dev <br />
git checkout 1-createIdentification <br />

### On commit avec indentification

git add . (ou --all si suppressions) <br /> 
git commit -am "changement #1" <br />

### On push sur github
git push origin 1-createIdentification <br />

### Pullrequest
On va sur https://github.com/UlyseoCorp/Ulyseo <br /> 
On créer la pull request de sa branche (elle apparait automatiquement en orange normallement après le push d'une branche) <br /> 
On met un titre parlant<br>
On met le numéro de l'issue à résoudre dans la description (ex: Résolution du problème #1 )<br/>
On vérifie que les jobs travis soit ok <br /> 
On merge automatiquement si pas de conflits<br /> 

### Si il y a des conflits: on merge manuellement
#### Le merge
git checkout dev <br />
git fetch <br />
git pull origin dev <br />
git merge 1-createIdentification <br />
#### La résolution des conflits
On clic droit sur le projet dans eclipse, puis team > merge tool <br />
On résoud les conflits <br />
git add . <br />
git commit -am  "merge solve #1" <br />
git push origin dev<br />

