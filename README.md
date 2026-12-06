# Outils SI-INSIDE

Des outils gratuits à télécharger : guides, fiches et ressources prêtes à l'emploi.
Chaque outil existe en **PDF** (à télécharger, lire sur téléphone ou imprimer) et en version **à lire en ligne**.
Sur la page d'un PDF, clique sur l'icône ⬇ (*Download raw file*) en haut à droite pour l'enregistrer.

> Le dossier s'enrichit au fil des vidéos : chaque nouvel outil est décrit dans la liste ci-dessous dès sa mise en ligne.

---

## Les outils

### 1. Bibliothèque de commandes utilitaires pour ChatGPT

📕 **[Télécharger le PDF](pdf/guide_unifie_commandes_utilitaires_chatgpt.pdf)** · 📄 [Lire en ligne](guide_unifie_commandes_utilitaires_chatgpt.md)

**146 raccourcis de prompts** (`/mindmap`, `/feynman`, `/infographic`, `/photostudio`, `/onepager`…) classés en 11 thèmes : apprentissage, analyse et décision, productivité, visuels, retouche photo, studio virtuel, vidéo et réseaux sociaux, développement et diagrammes, business, documents, données.

- Un mode d'emploi rapide avec un modèle de prompt à remplir
- Des exemples complets prêts à copier (études, architecture, carrousels, portraits…)
- Le top 10 des commandes les plus utiles
- Les limites à connaître : ce sont des conventions de prompt, pas des commandes officielles

**Pour qui :** toute personne qui utilise ChatGPT au quotidien et veut des résultats plus structurés sans réécrire ses prompts à chaque fois.

---

### 2. mTLS sur le WAF : quel certificat enregistrer ?

📕 **[Télécharger le PDF](pdf/mtls-waf-certificats-feynman.pdf)** · 📄 [Lire en ligne](mtls-waf-certificats-feynman.md)

Une fiche pratique pour configurer l'**authentification mutuelle TLS** sur un WAF, expliquée avec la méthode Feynman (l'analogie du poste-frontière).

- La règle en une phrase : on fait confiance aux **autorités** (racine + intermédiaire), pas aux certificats clients
- Les idées fausses les plus courantes, et pourquoi un `.pfx` ne doit jamais circuler
- Le message type à envoyer au client
- Les contrôles et commandes `openssl` avant d'ajouter un certificat au bundle
- Comment garder le bundle de confiance propre dans le temps

**Pour qui :** ingénieurs réseau, sécurité et intégration qui exposent des API protégées par mTLS.

---

## Licence et usage

Ces outils sont partagés librement pour un usage personnel et professionnel. Si tu les repartages, cite la source : **SI-INSIDE**.
