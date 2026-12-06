MA PETITE RADIO — version 1
Application statique pour Safari iOS 12.5.7 / 12.5.8. Aucun compte, aucune dépendance externe JavaScript, aucune clé API. La connexion Internet est nécessaire pour les radios.

INSTALLATION GITHUB PAGES
1. Créer un dépôt PUBLIC distinct, ma-petite-radio (aucune donnée personnelle dans les fichiers).
2. Importer index.html, icon.png, README.txt et LICENSE à la racine du dépôt. Commit.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
4. Relever l'adresse affichée dans Settings > Pages et l'ouvrir dans Safari sur l'iPad.
5. Tester chaque station avant d'activer les restrictions. Safari > Partager > Sur l'écran d'accueil.

RESTRICTIONS iOS 12
Réglages > Temps d'écran > activer > appareil de mon enfant (si demandé). Définir un code parental distinct. Contenu et confidentialité > Restrictions de contenu > Contenu web > Sites web autorisés uniquement. Supprimer les sites préautorisés, ajouter l'adresse exacte de la page. Tester la lecture, puis ajouter uniquement les URL de flux nécessaires si elles sont bloquées :
https://icecast.radiofrance.fr/monpetitfranceinter-midfi.mp3
https://icecast.radiofrance.fr/fip-midfi.mp3
https://icecast.radiofrance.fr/francemusique-midfi.mp3
Si des redirections sont bloquées, ne pas autoriser un domaine large à l'aveugle. Tester la navigation bloquée et la lecture. Le filtrage iOS n'est pas un pare-feu réseau.
Dans Achats dans l'iTunes et l'App Store, bloquer installations, suppressions et achats. Dans Apps autorisées, désactiver Siri, appareil photo, FaceTime, etc., mais garder Safari actif. Bloquer les modifications de compte et de code si disponibles.
Réglages > Général > Accessibilité > Accès guidé. Définir un code distinct. Ouvrir le raccourci, triple-clic bouton principal > Options : toucher et volume actifs, bouton veille selon préférence, pas de limite de temps > Démarrer. Si le raccourci ne fonctionne pas avec Accès guidé, utiliser Safari et bloquer la zone de barre d'adresse et de navigation, si possible sans gêner les boutons.
Tester après veille, perte de réseau, redémarrage, sortie forcée. Accès guidé n'est pas un mode kiosque supervisé persistant garanti.

MODIFIER LES RADIOS
Éditer la variable stations dans index.html. Seules les adresses HTTPS du domaine icecast.radiofrance.fr sont permises par la politique CSP actuelle. Pour un autre hébergeur de flux, adapter aussi media-src dans la balise Content-Security-Policy et les restrictions iOS. FIP et France Musique ne sont pas des radios exclusivement enfant : vérifier les programmes et supprimer si nécessaire. Les flux sont diffusés par Radio France et peuvent changer.

Pas de test réel sur iPad effectué. La lecture audio et la compatibilité des restrictions doivent être vérifiées sur l'appareil.
