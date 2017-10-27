# Installation

Vous pouvez utiliser kettu au lieu du client Web d'origine pour administrer à distance votre application de transmission.

### Utilisation de variables d'environnement

Si vous essayez simplement de sortir, il est recommandé de définir la variable d'environnement TRANSMISSION_WEB_HOME sur le chemin racine de ce client Web. Ensuite, il suffit d'ouvrir l'emplacement sur le serveur Web de transmission (par exemple, localhost:9091) et cela fonctionnera.

### Installation manuelle

Déplacez les fichiers kettu au bon endroit, et la prochaine fois que vous démarrerez Transmission, il utilisera kettu. Si vous utilisez le démon, vous pouvez simplement l'envoyer a SIGHUB.

## Linux

Sans écraser l'interface Web par défaut, vous pouvez déposer les fichiers dans kettu: ~/.local/share/transmission/web/.

## Sur Mac OS X

Dans les nightlies pré-v2.0 sur le mac, vous pouvez simplement déposer kettu à ~/Library/Application Support/Transmission/web/. Dans les versions les plus récentes, l'interface Web est située à /Applications/Transmission.app/Contents/Resources/web/et devrait être remplacée ici.

## Configuration

kettu prend en charge la sélection facile d'un emplacement prédéfini pour télécharger vos torrents. Placez les emplacements dans le config/location.jsfichier de configuration. Voir config/locations.js.example pour un exemple.
