# Tranche AI — Version Android (APK)

Tranche AI est un assistant IA personnel autonome pour **Android**. Il combine une interface vocale fluide, un compagnon ninja interactif, des moteurs cloud rapides et une IA locale 100 % hors ligne.

> Vous cherchez la version PC Windows (code source complet, Claude Code MCP/CLI, LM Studio et Voice ID) ? Rendez-vous sur **[Tranche-X1/tranche-ai-pc](https://github.com/Tranche-X1/tranche-ai-pc)**.

## Fonctionnalités principales (Android)

### Voix et interaction naturelle
- **Activation vocale « Hey Tranche »** : reconnaissance vocale Android native en continu.
- **Synthèse vocale naturelle** : voix Gemini TTS configurables et voix locale de l'appareil.
- **Compagnon ninja interactif** : physique 360° avec accéléromètre et gyroscope, lancer avec inertie, effets sonores et animations.

### IA hybride (Cloud + Hors ligne)
- **Mode Cloud autonome** : bascule automatique entre **Gemini**, **Anthropic (Claude Sonnet / Haiku)**, **Groq** et **DeepSeek**, avec recherche web temps réel.
- **Mode Hors ligne (LiteRT-LM)** : téléchargement à la demande directement depuis l'application avec vérification d'intégrité SHA-256 :
  - `Qwen2.5-1.5B-Instruct` (1,6 Go, recommandé pour 8 Go de RAM si tu as un téléphone du pauvre comme moi)
  - `NVIDIA Nemotron 3.5 Bolt E4B` (4,4 Go, appareils 12 Go+ de RAM)
- **Gestion RAM et batterie** : mode CPU par défaut (GPU en option) et libération automatique de la mémoire en arrière-plan.

### Pièces jointes, Plugins et MCP
- **Analyse de fichiers** : photos, PDF et documents texte via Gemini ou Anthropic.
- **Connecteurs natifs Android** : **Microsoft Outlook** (e-mails et agenda), **Google** (Gmail, Agenda et Drive via OAuth PKCE), **Notion** et serveurs **MCP HTTPS** externes.

### Sécurité et confidentialité
- **APK durci** : code obfusqué (R8), HTTPS strict (`cleartext: false`), sauvegardes Android désactivées (`allowBackup: false`), vérification `SHA-256` des modèles locaux.
- Aucune clé API stockée dans ce dépôt : vos clés restent uniquement sur votre téléphone.

## Téléchargement et mise à jour

1. Téléchargez le dernier APK dans **[Releases](https://github.com/Tranche-X1/tranche-ai-android/releases/latest)**.
2. Installez le fichier `.apk` sur votre téléphone Android.
3. Ouvrez **Paramètres** pour renseigner vos clés API (Gemini, Anthropic, Groq ou DeepSeek) ou télécharger un modèle hors ligne en Wi-Fi.
4. Les mises à jour suivantes sont détectées automatiquement dans **Paramètres > Mises à jour (Android)** via `version.json`, sans perdre vos réglages.

## Guide complet

Consultez la procédure complète (création des clés API, configuration Google OAuth, Outlook, Notion et IA locale) :
**[GUIDE_UTILISATION_TRANCHE_AI.md](./GUIDE_UTILISATION_TRANCHE_AI.md)**

## Contenu de ce dépôt

Ce dépôt est le canal officiel de distribution des releases Android de Tranche AI :
- `version.json` : manifeste de version (build, URL de release, empreinte SHA-256 et notes).
- `GUIDE_UTILISATION_TRANCHE_AI.md` : guide complet PC et Android.
- **GitHub Releases** : fichiers `.apk` signés prêts à installer.
