# Sécurité de MathDys

## Signaler une faille

Merci de **ne pas** ouvrir d'*Issue* publique pour une faille de sécurité.
Écrivez plutôt à **git.public@protonmail.com** (objet : « MathDys — sécurité ») en décrivant :
- ce que la faille permet de faire ;
- comment la reproduire (un fichier `.mathdys` d'exemple aide beaucoup) ;
- le navigateur utilisé.

Vous recevrez une réponse dès que possible, et la correction sera publiée dans le [CHANGELOG](CHANGELOG.md).

## Ce que MathDys protège

- **Les cahiers restent chez l'élève** : aucun compte, aucun serveur, aucune donnée envoyée. Tout est dans le navigateur et dans les fichiers `.mathdys` de l'élève.
- **Les fichiers ouverts sont vérifiés** : un fichier `.mathdys` venant de quelqu'un d'autre ne peut rien exécuter ni contacter d'autre site.
- **Aucun autre site contacté** quand le dossier `lib/` est installé (éditeur de formules et polices dans le dépôt).
- **Politique de sécurité (CSP)** dans `index.html` : seuls les scripts du site peuvent s'exécuter.

## Ce que MathDys ne peut pas garantir

- **Le mode examen n'est pas un verrou** : il coupe les aides et affiche un bandeau, mais un élève à l'aise en informatique peut le contourner (outils du navigateur, autre onglet, autre logiciel). La surveillance du professeur reste nécessaire.
- **Les lignes d'énoncé 🔒 d'une fiche** empêchent les modifications par erreur, pas la triche : le mode professeur se coche dans les réglages.
- **Un ordinateur partagé** : les pages sont gardées dans le navigateur de l'ordinateur. Sur un poste partagé, enregistrez vos pages dans un fichier puis supprimez-les (📚 Pages → 🗑), ou utilisez une session à votre nom.
