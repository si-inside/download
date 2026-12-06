# mTLS sur le WAF : quel certificat enregistrer ?

*Synthèse en suivant la méthode Feynman : expliquer simplement, repérer les idées fausses, reformuler, puis appliquer.*

---

## 1. L'explication la plus simple possible

Prends un poste-frontière.

- Le **voyageur**, c'est le client qui appelle ton API.
- Son **passeport**, c'est le certificat client (la feuille).
- La **préfecture** qui a délivré le passeport, c'est la CA intermédiaire.
- L'**État** qui a autorisé la préfecture, c'est la CA racine.
- Le **douanier**, c'est ton WAF.

Le douanier ne garde pas une photocopie du passeport de chaque voyageur. Il sait reconnaître les tampons de l'État et des préfectures. Quand un voyageur se présente, il vérifie que le passeport a bien été délivré par une préfecture qu'il connaît, elle-même rattachée à un État qu'il connaît, et que le passeport n'est ni expiré ni annulé.

Reste un détail qui compte : le voyageur prouve que le passeport est bien le sien avec son visage. C'est la **clé privée**. Personne ne la confie au douanier. Ça n'aurait aucun sens.

**Traduit en mTLS :**

1. Le client envoie son certificat (et normalement l'intermédiaire avec).
2. Il prouve qu'il possède la clé privée correspondante en signant un élément de la poignée de main TLS.
3. Le WAF reconstruit la chaîne feuille → intermédiaire → racine à partir de son **bundle de CA de confiance**.
4. Si la chaîne remonte à une autorité du bundle, que rien n'est expiré ni révoqué, le client passe.

Donc **dans le bundle, on met les autorités (racine + intermédiaire), pas les clients**.

---

## 2. Les idées fausses qui reviennent

| Ce qu'on entend | Ce qui se passe vraiment |
|---|---|
| « Il faut le certificat du client sur le WAF » | Non. Le WAF fait confiance à l'autorité qui l'a émis. Le certificat du client arrive tout seul pendant la poignée de main. |
| « Je t'envoie mon .pfx, c'est mon certificat » | Un .pfx contient le certificat **et la clé privée**. C'est donner son passeport *et* son visage. Voir §5. |
| « La racine suffit » | Oui si le client envoie l'intermédiaire. S'il n'envoie que sa feuille, sans l'intermédiaire dans le bundle la chaîne ne se reconstruit pas. Mettre les deux évite la question. |
| « Plus il y a de certificats dans le bundle, plus c'est sûr » | C'est l'inverse. Chaque CA ajoutée, c'est tous les certificats qu'elle a émis qui deviennent acceptés. |
| « Mettre la feuille en plus, ça ne gêne pas » | Souvent vrai, mais son DN est alors envoyé à toute personne qui se connecte (liste des CA acceptées). Et sur un WAF qui accepte les chaînes partielles, la feuille devient une ancre de confiance à part entière. |

---

## 3. La règle en une phrase

> **Je demande au client la chaîne de l'autorité qui a signé son certificat client (racine + intermédiaire), en format public, sans clé privée. Son propre certificat ne me sert qu'à vérifier, jamais à le mettre dans le bundle.**

Une nuance qui a son importance : si le client utilise une **CA publique ou une PKI partagée** (la racine de tout son groupe, une CA commerciale), faire confiance à cette racine revient à accepter n'importe quel certificat qu'elle a émis. Dans ce cas, on ajoute un filtrage sur le Subject DN ou l'empreinte du client. Là, et seulement là, sa feuille te sert : pour récupérer son DN ou son empreinte.

---

## 4. Ce que je demande au client (message type)

> Bonjour,
>
> Pour activer l'authentification mutuelle (mTLS) sur notre WAF, merci de nous transmettre **la chaîne de certification de l'autorité qui a émis votre certificat client** :
>
> - le certificat de la **CA racine** ;
> - le ou les certificats de la ou des **CA intermédiaires**.
>
> Format attendu : **.pem, .crt ou .cer (Base64)**, ou un **.p7b**.
>
> Merci de **ne pas nous envoyer de .pfx, .p12 ou .key** : ces fichiers contiennent votre clé privée, qui ne doit jamais quitter votre système.
>
> Vous pouvez joindre en complément votre certificat client **public** (.cer) : il nous servira uniquement à valider la chaîne avant la mise en production.
>
> Côté client, pensez à configurer votre appel pour qu'il envoie le certificat **avec son intermédiaire**, et vérifiez que le certificat porte bien l'usage étendu *Client Authentication*.

---

## 5. Le cas du .pfx reçu aujourd'hui

Un .pfx (ou .p12) est un conteneur PKCS#12 : certificat + chaîne + **clé privée**, protégés par un mot de passe. Si le mot de passe est arrivé dans le même mail, ou par un autre canal, la clé est lisible par n'importe qui ayant accès à ces messages.

**Ce que je fais :**

1. **Je ne l'installe nulle part.** Le WAF n'a pas besoin de la clé du client.
2. Si j'ai besoin des CA tout de suite, j'extrais **uniquement les certificats publics** (la clé est déjà exposée de toute façon, l'ouvrir ne change rien) :
   ```bash
   # Uniquement les CA (racine + intermédiaires), sans clé
   openssl pkcs12 -in client.pfx -cacerts -nokeys -out ca-client.pem

   # Le certificat client seul, sans clé (pour vérifier ou récupérer le DN)
   openssl pkcs12 -in client.pfx -clcerts -nokeys -out client.pem

   # OpenSSL 3 sur un vieux .pfx : ajouter -legacy si erreur "unsupported"
   ```
   Si `ca-client.pem` est vide, le client n'a pas mis la chaîne dans le .pfx : il faut la lui redemander.
3. **Je supprime le .pfx** partout où il traîne : mail, pièce jointe du ticket, dossier Téléchargements, partage.
4. **Je préviens le client** que sa clé privée a circulé et doit être considérée comme compromise. Idéalement : révocation et réémission du certificat. Ce n'est pas à moi de trancher, mais c'est à moi de le signaler.

---

## 6. Contrôles avant d'ajouter quoi que ce soit au bundle

**Qu'est-ce que j'ai reçu ?**

| Extension | Contenu | Je l'accepte ? |
|---|---|---|
| .pem / .crt / .cer (Base64) | Certificat(s) public(s) | Oui |
| .cer / .der (binaire) | Certificat public, encodé en DER | Oui, après conversion |
| .p7b / .p7c | Chaîne de certificats publics | Oui, après conversion |
| .pfx / .p12 | Certificats **+ clé privée** | Non (voir §5) |
| .key | **Clé privée** | Non |
| .csr | Demande de certificat | Inutile ici |

**Conversions utiles :**
```bash
# DER -> PEM
openssl x509 -inform DER -in fichier.cer -out fichier.pem

# P7B -> PEM (sort tous les certificats de la chaîne)
openssl pkcs7 -print_certs -in fichier.p7b -out fichier.pem
# (si le .p7b est en binaire : ajouter -inform DER)
```

**Lire un certificat :**
```bash
openssl x509 -in fichier.pem -noout -subject -issuer -dates -fingerprint -sha256
```

**Est-ce une autorité ou une feuille ?** C'est LE contrôle qui répond à « est-ce que ça va dans le bundle » :
```bash
openssl x509 -in fichier.pem -noout -ext basicConstraints
```
- `CA:TRUE` → c'est une autorité, elle peut aller dans le bundle.
- `CA:FALSE` (ou rien) → c'est une feuille, elle ne va pas dans le bundle.
- Subject identique à Issuer → c'est une racine (auto-signée).

**Pas de clé privée cachée dans le fichier ?**
```bash
grep -c "PRIVATE KEY" fichier.pem    # doit renvoyer 0
```

**La chaîne fonctionne-t-elle ?** Avec le certificat public du client :
```bash
openssl verify -CAfile ca-client.pem client.pem
# attendu : client.pem: OK
```

**Après mise en place, ce que voit le client :**
```bash
openssl s_client -connect mon-waf:443 -servername mon-api.exemple.fr \
  -cert client.pem -key client.key
# Cherche "Acceptable client certificate CA names" : la liste des CA de ton bundle
# Cherche "Verify return code: 0 (ok)"
```
(Ce test-là se lance côté client, ou par toi avec un certificat de test : jamais avec la clé d'un vrai client.)

---

## 7. Tenir le bundle propre au quotidien

OpenSSL ignore le texte placé en dehors des blocs `BEGIN/END`. J'en profite pour annoter chaque entrée :

```
# ===== Client : ACME Logistique =====
# Rôle : CA intermédiaire "ACME Issuing CA 2"
# Expire : 2029-03-14
# Ajouté le 2026-11-26 - ticket INC123456
-----BEGIN CERTIFICATE-----
...
-----END CERTIFICATE-----
```

Quelques habitudes qui évitent les surprises :

- **Une CA = une entrée.** Si deux clients ont la même autorité, elle n'apparaît qu'une fois.
- **Ordre recommandé** : intermédiaire puis sa racine, client par client. Ce n'est pas obligatoire pour la validation, mais c'est lisible.
- **Surveiller les dates d'expiration des CA** du bundle, pas seulement celles des certificats clients.
- **Le bundle est partagé** : une erreur de syntaxe ou un fichier mal converti peut couper *tous* les clients. Je valide avant de recharger (`nginx -t`, ou l'équivalent du WAF).
- **Profondeur de vérification** cohérente avec la chaîne la plus longue du bundle (2 pour feuille → intermédiaire → racine).
- **Révocation** : la CRL ou l'OCSP des intermédiaires, sinon un certificat révoqué chez le client continue de passer chez moi.

---

## 8. Le test Feynman : l'expliquer à un client en trente secondes

> « Je n'ai pas besoin de votre certificat, j'ai besoin de savoir qui vous l'a délivré. Envoyez-moi la racine et l'intermédiaire de votre autorité, en .cer ou .pem. Votre clé privée, elle, ne sort jamais de chez vous : si vous m'envoyez un .pfx, je dois vous demander de refaire votre certificat. »
