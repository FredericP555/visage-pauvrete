# La pauvreté en Corse, commune par commune

Qui vit sous le seuil de pauvreté en Corse ? Où vivent ces personnes ? Que peut-on dire de l’évolution de leur situation ? Les trois entrées de l’observatoire sont **Comprendre la pauvreté**, **Ma commune** et **Classement des communes**.

[Observatoire sur fpoletti.fr](https://fpoletti.fr/dossiers/le-visage-de-la-pauvrete/) · [Version autonome sur GitHub Pages](https://fredericp555.github.io/visage-pauvrete/)

## Par où commencer la prochaine mise à jour ?

**Identifier d’abord la source qui a changé.** Une nouvelle livraison mensuelle de la CAF peut justifier une actualisation régionale et départementale alors que les données communales, le recensement et les revenus restent à leurs millésimes respectifs.

Il existe deux versions à publier. GitHub Pages sert le fichier [index.html](index.html), qui contient les données et le code de l’application. Sur fpoletti.fr, la page WordPress « Le visage de la pauvreté » (ID 3932) contient son propre bloc HTML personnalisé, avec trois champs **HTML**, **CSS** et **JavaScript**. Une fusion sur GitHub ne met donc pas la page du blog à jour.

1. Partir de la dernière version de `main` et ouvrir une branche de travail. Relever le commit de départ. Sauvegarder aussi les trois champs **actuellement publiés** dans WordPress, car le blog peut avoir reçu une correction propre au mobile.
2. Rassembler les pièces de la précédente livraison. La bibliothèque du projet contient notamment `extraction_dossier_complet_corse(1).zip`, `Dictionnaire_pauvrete_Corse.zip`, `Pieces_audit_pauvrete_Corse.zip` et `Observatoire_Corse_bloc_WordPress.zip`. Cette dernière archive contient les trois champs WordPress. Pour reprendre le millésime déjà extrait, réutiliser l’extraction contrôlée.
3. Pour chaque source actualisée, noter le lien officiel, le nom du fichier, la date de récupération, la période observée, la géographie et les changements de définition ou de couverture. Conserver l’ancienne livraison pour pouvoir expliquer un écart.

## Quelles sources reprendre ?

| Source | Point de départ de la version de décembre 2026 | Travail à refaire lors d’une livraison |
|---|---|---|
| **Insee, Filosofi 2** | Revenus 2023. Sur 360 communes, 185 médianes de niveau de vie et 26 taux de pauvreté publiés. | Vérifier les indicateurs disponibles séparément pour les communes, les deux départements et la région. Recompter les valeurs publiées, relever les gains et pertes par code commune, vérifier le seuil de pauvreté et sa source avant d’actualiser le simulateur. |
| **Insee, Dossier complet – recensement** | Portrait social 2023 et comparaisons 2012, 2017, 2023 selon les tableaux. | Reprendre les séries documentées dans le dictionnaire, leurs unités, leurs dénominateurs et les années dont l’Insee autorise la comparaison. Contrôler les changements de nomenclature et de périmètre géographique. |
| **CAF, toutes prestations – communes** | Décembre 2024 disponible pour 355 communes. Quatre fiches ont seulement un décembre plus ancien et une fiche n’a aucune observation. | Chercher le dernier décembre consolidé. Conserver le mois et l’année propres à chaque fiche. Une observation ancienne peut être affichée comme archive. La comparaison commune/département/Corse exige le même mois pour les trois colonnes. |
| **CAF, toutes prestations – départements** | Mai 2026 pour les portraits Corse, Corse-du-Sud et Haute-Corse. Décembre 2024 sert aussi de référence dans « Ma commune ». | Récupérer le dernier mois consolidé commun aux deux départements **et** le mois de décembre des fiches communales. Utiliser les totaux départementaux publiés. Pour la Corse, vérifier le total régional ou la somme des deux départements à champ et période identiques. |
| **Insee, Filosofi historique** | Comparaisons 2016–2021, déciles, inégalités et profils détaillés selon disponibilité. | Conserver les séries et les explications historiques. La rupture entre Filosofi et Filosofi 2 interdit d’interpréter l’écart 2021–2023 comme une évolution mesurée. Vérifier la comparabilité de chaque nouveau millésime dans sa notice. |

**Sources à ouvrir** · [Filosofi 2](https://www.insee.fr/fr/statistiques/8984752) · [Base du Dossier complet](https://www.insee.fr/fr/statistiques/5359146) · [Dossier complet de Bastia](https://www.insee.fr/fr/statistiques/2011101?geo=COM-2B033) · [CAF, communes](https://data.caf.fr/explore/dataset/s_ben_com_f/) · [CAF, départements](https://data.caf.fr/explore/dataset/s_ben_dep/)

## Comment passer des fichiers aux chiffres affichés ?

- **Territoires et valeurs absentes.** Rapprocher les codes Insee comme du texte, en conservant les préfixes `2A` et `2B`. Vérifier les doublons et les codes sans correspondance. Pour la géographie de référence actuelle, on attend 124 communes en Corse-du-Sud et 236 en Haute-Corse. Vérifier les unités, les multiplicateurs et les statuts de diffusion avant de convertir une valeur. Une case absente ou confidentielle reste absente à l’écran et sort du classement concerné.
- **Recensement.** Calculer les parts par `100 × numérateur / dénominateur` sur les effectifs pondérés d’origine. Arrondir les nombres de personnes, de familles et de logements **à l’affichage seulement**. Un dénominateur nul donne une part indisponible. Pour les trois classements sociaux actuels, les bases sont les actifs de 15 à 64 ans pour le chômage (`EMP_T4`), les résidences principales classées pour la suroccupation (`LOG_T7`) et les familles avec enfants pour la monoparentalité (`FAM_T3`). Garder visibles le dénominateur, le filtre de taille et le filtre d’effectif minimal.
- **Pauvreté monétaire.** Le taux porte sur les personnes du champ Filosofi. La médiane partage la population en deux et s’exprime en euros par an et par unité de consommation. Le premier décile est le seuil sous lequel vivent les 10 % les plus modestes. Une médiane basse ne permet pas de déduire un taux communal manquant. Ne pas appliquer un taux historique aux effectifs du dernier recensement.
- **CAF.** Distinguer les foyers allocataires des personnes couvertes. Pour la part des foyers qui touchent une aide, diviser les foyers recevant cette aide par l’ensemble des foyers allocataires du même territoire et du même mois. Le RSA, la prime d’activité et les aides au logement peuvent se cumuler et ne couvrent pas toutes les prestations. Les effectifs communaux sont arrondis au multiple de cinq. Un zéro diffusé peut être un arrondi. La version actuelle masque les parts communales sous 200 foyers et signale les autres comme approximatives. Une hausse du nombre d’allocataires ne mesure pas à elle seule une hausse de la pauvreté.

## Où reporter les changements ?

Dans `index.html`, rechercher ces repères JavaScript. Le dépôt contient la page autonome. Vérifier les calculs avant d’y reporter les résultats.

| Repère | Ce qu’il faut revoir |
|---|---|
| `const [M,I,regions,old]` | Données communales, dictionnaire des indicateurs, références territoriales et archives. Préserver les années précédentes et vérifier les indices de période utilisés à l’affichage et au classement. |
| `cafCommunes`, `territoryCafFigures`, `cafComparison` | Mettre à jour les effectifs et les périodes ensemble. Vérifier les clés telles que `2024-12`, le test de l’année communale et les libellés de tableau. |
| `communePortraits`, `townSummary` | Relire le portrait de chaque commune et sa rubrique « Sources du portrait ». Viser cinq lignes, privilégier un fait local éclairant, dater chaque constat et retenir une donnée CAF lorsqu’elle aide à comprendre la situation locale. |
| `socialMeasures`, `socialRanking` | Contrôler les formules, les bases trop petites, les communes classables et les ex æquo au niveau de précision affiché. |

**Contrôle rapide de la couverture.** Depuis la racine du dépôt, cette commande Python 3 lit les données embarquées dans la version autonome. La sélection des codes communaux est importante car la même structure contient aussi la Corse et les deux départements.

```sh
python3 - <<'PYTHON'
import json
import re
from collections import Counter
from pathlib import Path

page = Path("index.html").read_text(encoding="utf-8")
def donnees(apres):
    return json.JSONDecoder().raw_decode(page.split(apres, 1)[1].lstrip())[0]

territoires = donnees("const [M,I,regions,old]=")[0]
communes = {c: v for c, v in territoires.items() if re.fullmatch(r"2[AB][0-9]{3}", c)}
caf = donnees("const cafCommunes =")
assert set(caf) == set(communes), "Codes communaux à rapprocher"
print("Communes :", len(communes))
for champ in ("med", "tp"):
    print(champ, "publié :", sum(v[champ] is not None for v in communes.values()))
print("CAF par décembre :", Counter(v[0] if v else "absent" for v in caf.values()))
PYTHON
```

Pour contrôler l’affichage, vérifier que les graphiques 2023 par âge, sexe et occupation du logement ont la même échelle (0 à 40 %) et un repère au taux global du territoire. Si un futur taux dépasse 40 %, ajuster ensemble les trois axes avant publication. Le tableau des taux communaux est trié sans rang individuel. Réexaminer à chaque millésime la précision de diffusion prévue par l’Insee. Pour le recensement, une proportion fondée sur moins de 50 unités de référence avant arrondi est masquée dans la fiche et exclue du classement et du commentaire local. Les effectifs restent consultables en détail. Ce seuil est un choix éditorial distinct des règles de diffusion de l’Insee et du seuil de 200 foyers utilisé pour les parts CAF.

Relire aussi les textes des trois portraits territoriaux, le calculateur de seuils, les titres, les sources et les encadrés « Comment lire ce tableau ? ». Rechercher les anciens mois, années et chiffres dans le HTML **et** le JavaScript. Certaines mentions datées appartiennent aux archives et doivent rester en place.

## Comment valider puis publier ?

1. **Contrôler les données.** Produire un bilan par source indiquant le nombre de communes, valeurs disponibles et manquantes, dénominateurs nuls, périodes CAF anciennes, écarts par rapport à la livraison précédente. Vérifier toutes les fiches et les classements pour détecter les doublons et les affichages `NaN`, `Infinity` ou `undefined`. Documenter les écarts inexpliqués avant publication.
2. **Faire quelques vérifications traçables jusqu’à la source.** Pour la référence 2023, Bastia doit afficher 25,9 % de pauvreté et une médiane annuelle de 22 880 €. Tester aussi Afa (taux publié en 2023), Campana (petit dénominateur), une commune sans taux publié et une fiche sans CAF au mois de comparaison. Refaire ces contrôles avec les valeurs officielles du nouveau millésime. Vérifier au moins une fiche historique, les références départementales, le calculateur pour une personne seule puis une famille, et les filtres de classement.
3. **Valider la version GitHub.** Ouvrir `index.html` dans un navigateur. Parcourir les trois onglets, sélectionner une commune depuis le classement et vérifier les tableaux. Ouvrir une proposition de fusion résumant sources, périodes, couvertures, exceptions et tests. Après validation, fusionner dans `main` puis vérifier la version GitHub Pages.
4. **Publier dans WordPress.** Ouvrir la page 3932 et éditer son bloc HTML personnalisé. Partir des trois champs sauvegardés, y reporter les mêmes données et textes validés, puis prévisualiser. Le champ HTML contient le conteneur et le modèle de la page, le CSS ses styles et le JavaScript ses données et interactions. Conserver l’initialisation qui isole les styles du thème et les événements des boutons. Coller chaque contenu dans le champ correspondant, sans balises enveloppantes pour le CSS et le JavaScript. Cliquer sur **Mettre à jour** dans le bloc, puis enregistrer la page.
5. **Tester la page publique hors de l’éditeur.** Sur ordinateur et téléphone, vérifier la lisibilité à l’ouverture **et après avoir touché chacun** des trois onglets et des trois territoires. Contrôler le contraste texte/fond de la sélection, la recherche de commune, les données CAF, les classements et le calculateur. Comparer les chiffres témoins avec GitHub Pages. Ces vérifications ont déjà permis de repérer une transformation du JavaScript par WordPress et un onglet sélectionné blanc sur fond transparent.
6. **Archiver la livraison.** Conserver la date, le commit, les fichiers sources, les formules, le bilan de couverture, les vérifications et une nouvelle copie des trois champs WordPress. En cas d’erreur sur le blog, restaurer sa révision précédente ou les trois champs sauvegardés ensemble. Si la version autonome est également touchée, rétablir séparément le dernier commit validé par une proposition d’annulation sur GitHub. Vérifier à nouveau chaque page restaurée.
