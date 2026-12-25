# SEVENEDUC – site vitrine
Site statique généré, sans compte, base de données ni formulaire de collecte. Brevo gère la capture des coordonnées et les suites email ; Chariow héberge le contenu des formations. Le site n'envoie aucune donnée personnelle.
## Ajouter une formation
Le catalogue est la propriété `courses` de `content/site.json`. Dupliquez une entrée existante, donnez-lui un slug distinct, le titre, la gamme, sa description, les contenus, les images, la durée/tarif et **son URL HTTPS Brevo**. Laissez `published:false` tant qu'elle n'est pas prête. Une seule entrée `featured:true` pilote la formation mise en avant à l'accueil. Les visuels sont stockés dans assets/. Lancez `node build.mjs` pour actualiser automatiquement la page d'accueil, le catalogue filtrable et chaque nouvelle page de formation accessible à /formations/{slug}/. Pour la page détaillée, un coffret paysage facultatif peut être ajouté avec `heroPack` et `heroPackAlt` (image 1200 × 627 px). Sans coffret, les couvertures existantes restent utilisées. Ne modifiez pas dist manuellement.
Pour une formation gratuite, indiquez `priceLabel: "Gratuit"` : les boutons préciseront automatiquement « Découvrir la formation gratuite » et « Accéder à la formation gratuite ». Pour un parcours payant, indiquez son tarif réel et son libellé d’inscription (`ctaLabel`). L’option `freeOfferPlanned` d’une gamme affiche « Formation gratuite en préparation » lorsqu’une offre gratuite est prévue mais pas encore publiée.
## Modifier le fondateur
Dans le même fichier, renseignez founder.name, bio, photo et activityPhoto. Les photos doivent être fournies et approuvées par le fondateur. Placez-les dans assets/ puis renseignez /assets/nom.webp.
-
## Avant ouverture des inscriptions
- Renseigner les liens Brevo réels, vérifier le parcours depuis un navigateur déconnecté et sur mobile, confirmer la redirection Chariow.
- Valider les contenus, la photo, la présentation et le logo ; aucun témoignage inventé.
- Remplacer les informations de confidentialité provisoires par les informations fiables et appropriées. Le fichier robots.txt bloque volontairement les robots en préversion ; le modifier uniquement au lancement si l'indexation est voulue.
- Le design peut être édité dans assets/style.css et la structure dans build.mjs.
