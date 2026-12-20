# Tranche AI

Tranche AI est un assistant IA personnel autonome disponible sur **PC Windows** et **Android (APK)**. Il combine une interface vocale fluide, un compagnon ninja interactif, des modèles cloud rapides et une IA locale hors ligne.

## Fonctionnalités principales

### Voix et interaction naturelle
- **Activation vocale "Hey Tranche"** : veille continue sur PC et reconnaissance vocale Android native.
- **Synthèse vocale naturelle** : voix Gemini TTS configurables avec lecture automatique des réponses et visualisation d'ondes vocales.
- **Compagnon ninja interactif** : physique 360° (accéléromètre et gyroscope sur mobile), lancer avec rotation réaliste (ou pas lol), effets sonores et animations.

### IA hybride (Cloud + Hors ligne)
- **Mode Cloud multi-fournisseurs** : bascule automatique entre **Gemini**, **Groq** et **DeepSeek**, avec recherche web temps réel pour vérifier les informations récentes.
- **Mode Hors ligne sur Android (LiteRT-LM)** : téléchargement à la demande directement depuis l'application, avec choix du modèle selon votre téléphone :
  - `Qwen2.5-1.5B-Instruct` (1,6 Go, recommandé pour 8 Go de RAM si tu as un téléphone du pauvre)
  - `NVIDIA Nemotron 3.5 Bolt E4B` (4,4 Go, raisonnement avancé)
- **Gestion RAM et batterie** : mode CPU par défaut (GPU activable en option) et libération automatique de la mémoire en arrière-plan ou après inactivité.

### Pièces jointes et productivité
- **Analyse de fichiers** : envoi d'images, de PDF et de documents texte (glisser-déposer sur PC, sélecteur sur mobile) avec visionneuse intégrée.
- **Plugins et MCP** : connecteur **Microsoft Outlook** (e-mails et agenda), **Notion**, recherche web temps réel et support de serveurs MCP HTTPS externes.

### Sécurité et confidentialité
- **Coffre local chiffré** : clés API chiffrées en `AES-256-GCM` sur PC, aucune clé stockée dans ce dépôt.
- **APK durci** : code obfusqué (R8), HTTPS strict (`cleartext: false`), sauvegardes Android désactivées (`allowBackup: false`), vérification d'intégrité `SHA-256` des modèles locaux téléchargés.

## Téléchargement et mise à jour (Android)

1. Téléchargez le dernier APK dans la section [Releases](https://github.com/Tranche-X1/tranche-ai-releases/releases/latest).
2. Installez le fichier `.apk` sur votre téléphone Android.
3. Ouvrez **Paramètres** dans l'application pour renseigner vos clés API (Gemini, Groq ou DeepSeek) ou télécharger un modèle hors ligne en Wi-Fi.
4. Deux modèles sont proposés par défaut, Qwen et Nvidia (Commencez avec un petit modèle comme Qwen2.5-1.5B).
5. Les mises à jour suivantes sont détectées automatiquement dans **Paramètres > Mises à jour (Android)** via le manifeste `version.json`, sans perdre vos clés ni vos réglages.

## Contenu de ce dépôt

Ce dépôt est le canal officiel de distribution des releases Android de Tranche AI :
- `version.json` : manifeste de version (numéro de build, URL de release, empreinte SHA-256 et notes).
- **GitHub Releases** : fichiers `.apk` signés prêts à installer.
