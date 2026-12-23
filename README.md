<div align="center">

# 🛡️ Snoway Token Shield

**Le coupe-circuit des tokens de bots Discord**

Un token publié ici est un token grillé : Discord le réinitialise, et plus personne ne peut s'en servir.

![Discord](https://img.shields.io/badge/Discord-Bot%20tokens-5865F2?style=for-the-badge&logo=discord&logoColor=white)
![Statut](https://img.shields.io/badge/Tokens-Inutilisables-ED4245?style=for-the-badge)
![SnowayBots](https://img.shields.io/badge/©-SnowayBots-2B2D31?style=for-the-badge)

[Mon token est ici](#-mon-token-est-ici-que-faire-) · [Comment ça marche](#-comment-ça-marche) · [Questions fréquentes](#-questions-fréquentes) · [Support](https://discord.gg/jWnakh63zG) · [English](#-english)

</div>

> [!IMPORTANT]
> **Aucun token présent dans ce dépôt n'est destiné à être utilisé.** Ils sont publiés volontairement, dans le seul but d'être invalidés. Ce n'est ni une fuite, ni un piratage.

## 📖 À quoi sert ce dépôt ?

Un token est le mot de passe d'un bot : celui qui le possède contrôle le bot. Lors d'une intervention sur nos services, comme un changement de base de données ou de chiffrement, les anciens tokens ne doivent plus pouvoir servir.

Plutôt que de laisser d'anciens tokens valides derrière nous, nous les faisons **réinitialiser par Discord** en les publiant ici.

## 🔧 Comment ça marche ?

```mermaid
flowchart LR
    A[Intervention Snoway] --> B[Anciens tokens publiés ici]
    B --> C[GitHub les détecte et alerte Discord]
    C --> D[Discord les réinitialise]
    D --> E[Le propriétaire génère un nouveau token]
```

1. Les anciens tokens sont ajoutés au fichier [`tokens`](tokens)
2. GitHub analyse les dépôts publics et reconnaît les tokens de bots Discord : c'est le [secret scanning](https://docs.github.com/en/code-security/concepts/secret-security/secret-scanning)
3. Discord, [partenaire de ce programme](https://github.blog/engineering/github-token-scanning-one-billion-tokens-identified-and-five-new-partners/), est alerté et réinitialise les tokens concernés
4. L'ancien token ne fonctionne plus, le propriétaire du bot en génère un nouveau

## 🔑 Mon token est ici, que faire ?

Vous avez reçu un message de Discord avec un lien vers ce dépôt ? Votre bot est hors ligne car son token a changé. Son compte, ses serveurs et ses paramètres Discord ne sont pas supprimés.

1. Ouvrez le [portail développeur Discord](https://discord.com/developers/applications)
2. Sélectionnez votre application, puis l'onglet **Bot**
3. Cliquez sur **Reset Token** et copiez le nouveau token
4. Remplacez l'ancien token partout où il était utilisé, puis redémarrez votre bot

> [!TIP]
> Le nouveau token ne s'affiche qu'une seule fois. Conservez-le en lieu sûr et ne l'envoyez jamais dans un salon Discord.

> [!WARNING]
> Votre token est dans la liste et votre bot fonctionne encore avec ? Réinitialisez-le vous-même sans attendre, avec les étapes ci-dessus.

## ❓ Questions fréquentes

<details>
<summary><b>Mon bot a-t-il été piraté ?</b></summary>

La présence de votre token ici ne signifie pas que votre bot a été piraté. En cas de doute, vérifiez les actions récentes du bot et les membres de votre équipe sur le portail développeur.

</details>

<details>
<summary><b>Quelqu'un peut-il utiliser un token de cette liste ?</b></summary>

Non, une fois réinitialisé par Discord, un token est définitivement inutilisable.

</details>

<details>
<summary><b>Pouvez-vous retirer mon token du dépôt ?</b></summary>

Ce n'est pas nécessaire : un token réinitialisé n'a plus aucune valeur. Le retirer du fichier ne l'effacerait pas non plus de l'historique Git.

</details>

<details>
<summary><b>Puis-je utiliser cette méthode pour mon propre token ?</b></summary>

Vous n'en avez pas besoin : le bouton **Reset Token** du portail développeur fait la même chose, immédiatement et sans rien publier.

</details>

## 🔒 Protéger son token

- Le garder dans un fichier `.env`, jamais directement dans le code
- Ajouter ce fichier au `.gitignore` avant le premier commit
- Ne jamais le partager, même avec une personne qui se présente comme membre du support Discord
- Le réinitialiser au moindre doute

## 🌍 English

**This repository is a kill switch for Discord bot tokens.** During Snoway maintenance, such as a database or encryption change, old tokens are published here on purpose. GitHub detects them and alerts Discord, which resets them so that nobody can use them.

**Is your token listed here?** This does not mean your bot was hacked. Open the [Discord Developer Portal](https://discord.com/developers/applications), select your application, go to **Bot**, click **Reset Token**, then replace the old token wherever you used it and restart your bot. If your bot still works with a token listed here, reset it now.

---

<div align="center">

**Une question ?** [Rejoignez le support Snoway](https://discord.gg/jWnakh63zG)

© SnowayBots

</div>
