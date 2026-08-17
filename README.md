# storytrace-legal

Les pages publiques de l'application **Storytrace**, publiées via GitHub Pages.

Google Play **refuse** une fiche sans URL de politique de confidentialité
publique et accessible sans compte ; App Store Connect **refuse** une fiche sans
**URL de l'assistance**. C'est la seule raison d'être de ce dépôt.

## Structure

```
privacy/index.html    → /privacy/    politique de confidentialité
terms/index.html      → /terms/      conditions d'utilisation
support/index.html    → /support/    assistance  ·  ajouté le 16 août 2026
```

Chaque page porte son propre style, en ligne. Aucun CDN, aucune police
distante, aucun script : les pages doivent se charger depuis n'importe où, y
compris derrière un réseau qui bloque les CDN, et depuis le navigateur intégré
d'un examinateur Apple.

Les trois URL sont écrites en dur dans l'app, dans **`lib/legal.js`**
(`PRIVACY_URL`, `TERMS_URL`, `SUPPORT_URL`). Renommer un dossier ici casse un
lien là-bas, en silence.

## Mettre à jour

Modifier le HTML, valider, pousser. GitHub Pages republie en une minute.
La date en tête de chaque document doit changer à chaque modification de fond —
c'est ce que les textes promettent eux-mêmes.

---

## 🚨 Le formulaire d'assistance — deux minutes à faire UNE fois

`support/index.html` propose deux chemins vers la même boîte :

1. **Un lien `mailto:`** vers `hervouetguillaume44so@gmail.com`. Il marche tout
   de suite, sans aucun réglage et sans aucun tiers.
2. **Un formulaire**, pour ceux qui n'ont pas d'application de courrier
   configurée.

**Une page statique ne peut pas envoyer de courrier** : il n'y a aucun serveur
derrière elle. Le formulaire passe donc par un relais, **FormSubmit**, retenu
parce qu'il ne demande **pas** de créer de compte.

### Les trois étapes, dans cet ordre

1. Pousse le dépôt, ouvre `/support/`, et **envoie-toi un message de test**.
2. Tu reçois un courrier de FormSubmit avec un **lien d'activation** : clique.
   ⚠️ Tant que ce n'est pas fait, le relais renvoie une page d'activation au
   lieu de transmettre — **et le message est perdu**.
3. Ce même courrier donne un **endpoint masqué** (`https://formsubmit.co/<chaîne>`).
   Remplace l'adresse dans l'attribut `action` du formulaire par cet endpoint :
   ton adresse ne sera plus écrite en clair dans une page publique, donc plus
   moissonnable par les robots à spam.

> ⚠️ **Ne donne pas cette URL à Apple avant d'avoir fait le test.** Un champ
> « URL de l'assistance » qui pointe vers un formulaire mort est exactement ce
> qu'un examinateur essaie.

### Ce que le formulaire a changé dans la politique de confidentialité

Elle affirmait *« nous ne collectons pas votre adresse électronique »*. Ce
n'est plus vrai le jour où ce champ existe : une section **Support messages** a
donc été ajoutée à `privacy/`, elle nomme FormSubmit, et la date en tête a été
avancée au 16 août 2026. Une politique fausse coûte plus cher que le formulaire
ne rapporte.

### Une seule adresse, partout

Les trois pages donnent **hervouetguillaume44so@gmail.com** — unifié le 16 août
2026 sur décision de Guillaume. `privacy/` et `terms/` portaient
`guillaume@hostcarefrance.fr` ; les deux dates en tête ont été avancées, parce
qu'une adresse de contact est une clause, pas une décoration.

> 🔻 **Ce qu'on assume en le faisant.** Une adresse Gmail en clair dans trois
> pages publiques sera moissonnée par les robots à spam — c'est le prix d'une
> page statique, et l'étape 3 ci-dessus ne retire l'adresse que du formulaire,
> pas des liens `mailto:`. Le jour où la boîte devient inutilisable, la sortie
> est un alias (`hervouetguillaume44so+storytrace@gmail.com`, qui arrive dans la
> même boîte et se filtre) ou une adresse sur un domaine à soi.

## Attention

Les conditions décrivent ce que l'abonnement change **réellement**. Deux
promesses ont été retirées le 28/07/2026 parce qu'elles étaient fausses :
« unlimited Cold Case review » (le Cold Case est gratuit pour tout le monde) et
« a new investigation every week » (aucun pipeline éditorial). Ne pas les
réintroduire sans que la fonction existe.

⚠️ Et depuis le 16 août 2026 il y a **trois** formules, dont une **à vie** qui
n'est pas un abonnement. `support/` renvoie déjà les demandes de remboursement
et d'annulation vers les magasins, qui sont les seuls à pouvoir les traiter.
