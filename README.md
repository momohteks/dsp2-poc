# Gestion Perso DSP2 (POC)

Proof of Concept personnel et non commercial visant à tester l'interrogation de comptes bancaires via l'API Open Banking (DSP2) d'Enable Banking (notamment BoursoBank et Hello bank!), avec export local des données (JSON / CSV).

## Statut du projet
- **Type :** Projet personnel / POC technique
- **Commercialisation :** Aucune (pas de service public, pas de revente, pas de collecte pour des tiers)
- **Périmètre :** Usage strictement privé en lecture seule (consultation de soldes et transactions)

## Politique de confidentialité (Privacy)
- **Aucune collecte tierce :** Ce dépôt ne contient aucun tracker, cookie publicitaire ou télémétrie vers des régies externes.
- **Stockage local :** Les jetons de session, fichiers JSON bruts et exports CSV restent sur l'infrastructure privée de l'auteur (ex. conteneur LXC / machine locale).
- **Authentification DSP2 :** Les identifiants bancaires ne sont pas saisis dans l'application ; le consentement passe par le flux OAuth / redirection de la banque via Enable Banking.
- **Révocation :** L'accès peut être révoqué à tout moment depuis l'espace client bancaire ou l'application Enable Banking.
- **Contact :** `momo@linutex.net`

## Conditions d'utilisation (Terms)
- **Usage réservé :** Ce code est fourni « en l'état » à des fins d'expérimentation personnelle. Aucune garantie de disponibilité, d'exactitude ou de continuité n'est fournie.
- **Responsabilité :** L'utilisateur reste seul responsable de la sécurisation de ses clés privées (`.pem` / `private.key`), de ses variables d'environnement et du respect des conditions d'Enable Banking et de son établissement bancaire.
- **Exclusion de fichiers sensibles :** Ne jamais publier de clés privées, certificats secrets, `session.json`, ni exports bancaires (`transactions.csv`, `*.json`) sur GitHub.
