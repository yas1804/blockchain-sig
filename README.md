# Blockchain avec signatures ECDSA et EdDSA (M1 SSI, module ARMO)

Étapes A, B et C du projet : couche cryptographique écrite from scratch (validée par les
vecteurs officiels puis comparée à la bibliothèque `cryptography`) et blockchain minimale
supportant ECDSA et Ed25519 dans le même réseau.

## Structure

```
sigcrypto/
  field.py        Euclide étendu, inverse, pow_mod, Barrett, Montgomery, Legendre, Tonelli-Shanks, Miller-Rabin
  weierstrass.py  coordonnées affines (référence) et jacobiennes (mul, mul_add de Shamir) ; secp256k1, P-256 (vecteurs RFC 6979 uniquement), courbe jouet y^2=x^3+2x+2 mod 17
  edwards.py      Ed25519, coordonnées étendues, formule d'addition unifiée et complète
  ecdsa.py        RFC 6979, signature low-s, vérification complète
  eddsa.py        Ed25519 (RFC 8032), vérification avec cofacteur et contrôle S < L
  scheme.py       interface SignatureScheme (keygen, public_key, sign, verify) pour la blockchain
  reference.py    mêmes interfaces avec la bibliothèque `cryptography`
blockchain/       étape C
  transaction.py  6 champs, message signé = champs 1 à 5 (avec séparation de domaine), txid
  merkle.py       racine, preuves d'appartenance ; feuille/nœud séparés, nœud impair promu (pas dupliqué)
  block.py        en-tête (hash précédent, racine de Merkle, nonce de minage), preuve de travail
  chain.py        état (soldes, nonces de compte), validation de bloc et de chaîne, mempool, minage
demo_chain.py     démo : deux schémas, preuve de Merkle, rejeu, falsification
tests/            tests unitaires (crypto + blockchain)
```

## Lancer les tests

```
pip install -r requirements.txt   # optionnel : seulement pour tests/test_reference.py
python3 -m unittest discover -s tests -t . -v
```

`tests/test_reference.py` est ignoré si `cryptography` n'est pas installée.

## Vecteurs de test couverts

- RFC 6979, annexe A.2.5 (P-256, SHA-256, messages « sample » et « test ») : nonce k, r et s.
- secp256k1 avec RFC 6979 et SHA-256 (clé 1, « Satoshi Nakamoto »), signature low-s.
- RFC 8032, section 7.1 : tests 1, 2, 3, 1024 et « SHA(abc) » (clé publique et signature identiques octet pour octet).
- Google Wycheproof v0.9rc5 : Ed25519 (210 cas) et ECDSA secp256k1/SHA-256 (476 cas, DER strict), dans `tests/vectors/`.
- Comparaison avec OpenSSL (`cryptography`) : clés, signatures déterministes et vérifications croisées.
- Exemple du rapport sur la courbe jouet : d = 7, z = 10, k = 3 donne (10, 14).

## Règles de la blockchain (étape C)

- Modèle de comptes : solde par clé publique, alimenté par la récompense de minage (50 par bloc).
- Une transaction doit porter `dernier_nonce_du_compte + 1` : le rejeu est refusé.
- Le type de schéma est dans le message signé ; la longueur de la clé doit correspondre au schéma.
- Signatures malléables refusées (ECDSA : low-s ; Ed25519 : S < L) : le txid d'une transaction ne peut pas être modifié par un tiers.
- Un bloc est refusé si : index, hash précédent, difficulté, preuve de travail, racine de Merkle, horodatage (>= précédent, <= maintenant + 2 h), clé du mineur ou une transaction est invalide.
- `Blockchain.is_valid()` revalide toute la chaîne depuis la genèse ; `from_json` refuse une chaîne invalide.
- Difficulté = nombre de zéros hexadécimaux en tête du hash (16^N essais en moyenne).

Limites assumées : une seule chaîne (pas de réseau ni de règle de la chaîne la plus longue), pas de frais de transaction, difficulté fixe, genèse sans allocation (les fonds viennent des récompenses).

## Performances

secp256k1 en jacobien est ~9x plus rapide qu'en affine (une seule inversion au lieu d'une par addition), au niveau d'Ed25519. À utiliser pour l'étape E (comparer à implémentation équivalente). Barrett et Montgomery sont fournis et testés mais non utilisés dans le chemin chaud : en Python pur, `%` natif est plus rapide.

## Limites connues (volontaires, à discuter dans le rapport)

- Multiplication scalaire **pas en temps constant** : code pédagogique, vulnérable aux canaux auxiliaires.
- Ed25519 : `eddsa.verify` (brut) accepte une clé de petit ordre ; `scheme.Ed25519.verify` la rejette (`edwards.is_small_order`).
- Ed25519 : vérification cofactored par défaut (RFC 8032 autorise les deux). OpenSSL est cofactorless : sur des clés à composante de torsion les résultats diffèrent. Un réseau doit imposer une seule règle.
- `ecdsa.sign_digest` accepte un nonce explicite pour les démonstrations d'attaque de l'étape D. Ne jamais l'utiliser pour signer.
