# Politique de sécurité — Tranche AI Android

## Protections actives dans l'APK

- **APK Android durci** : code obfusqué et réduit via R8 (`minifyEnabled true`), débogage désactivé en release.
- **HTTPS strict** : trafic en clair bloqué (`cleartext: false`), aucune connexion HTTP non chiffrée vers des serveurs distants.
- **Sauvegardes désactivées** : `android:allowBackup="false"` pour empêcher l'extraction des préférences ou clés locales via ADB/cloud backup.
- **Vérification d'intégrité SHA-256** : chaque modèle IA local LiteRT-LM téléchargé (Qwen2.5-1.5B, NVIDIA Nemotron 3.5 Bolt E4B) est vérifié par empreinte SHA-256 avant chargement.
- **Clés API locales uniquement** : aucune clé API n'est embarquée dans l'APK ni stockée sur GitHub ; vos clés restent sur votre appareil.
- **Authentification OAuth sécurisée** : flux OAuth PKCE S256 pour Google (Gmail, Agenda, Drive) et Device Code OAuth pour Microsoft Outlook.
- **Sécurité MCP et mises à jour** : liste blanche stricte sur les URL de téléchargement APK GitHub et protection anti-SSRF sur les serveurs MCP HTTPS.

## Signaler une vulnérabilité

Si vous découvrez une faille de sécurité, évitez de créer une Issue publique contenant un exploit actif.
Contactez le mainteneur directement via **GitHub Security Advisories** sur ce dépôt afin de coordonner un correctif responsable.
