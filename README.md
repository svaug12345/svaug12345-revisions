# 📚 Mes Révisions

Appli Android (PWA) pour réviser les leçons des enfants en s'amusant.
Hébergée sur GitHub Pages, comme Lecteur QR.

## En bref

- **En ligne** : https://baiji.fr/svaug12345-revisions/ (GitHub Pages), et sur le Play Store sous forme de TWA (voir « Appli Android »).
- **Technologies** : HTML, CSS et JavaScript sans étape de compilation (PWA avec `sw.js` pour le hors-ligne) ; dossier `android/` en Java/Gradle pour l'enveloppe Play Store ; `worker/` en JavaScript sur Cloudflare Workers (la « boîte aux lettres » des photos de leçons) ; `outils/` en Python pour fabriquer les sons.
- **Essayer sur son ordinateur** : à la racine du dépôt, lancer `python -m http.server 8000` puis ouvrir http://localhost:8000/ (un double-clic sur `index.html` ne suffit pas, le mode hors-ligne a besoin d'un serveur).
- **Mise en ligne** : tout ce qui arrive sur `main` est publié par GitHub Pages. Les demandes de leçons arrivent dans le dépôt privé `revisions-demandes`.

## Les fichiers

| Fichier | Rôle | On y touche ? |
|---|---|---|
| `lecons.json` | **Tout le contenu** : enfants, leçons, questions | ✅ oui, c'est le seul |
| `app.js` | Le moteur (écrans, jeux, scores) | non |
| `visuels.js` | Les schémas et animations des fiches | non |
| `style.css` | Couleurs et mise en page | rarement |
| `version.js` | Numéro de version du code | à chaque modif du code |
| `sw.js` | Mode hors-ligne | non |
| `index.html`, `manifest.json`, `icons/` | Page et installation Android | non |

## Mettre en ligne (une seule fois)

1. Créer un dépôt GitHub `svaug12345/svaug12345-revisions` (public).
2. Y déposer tous les fichiers (en gardant le dossier `icons/`).
3. *Settings → Pages → Branch : main / (root) → Save*.
4. Ouvrir `https://svaug12345.github.io/svaug12345-revisions/` dans Chrome sur le téléphone
   → menu ⋮ → **Ajouter à l'écran d'accueil**.

## Ajouter une leçon (depuis le téléphone)

1. App GitHub → dépôt `revisions` → `lecons.json` → ✏️ Modifier.
2. Copier un bloc de leçon existant, le coller à la suite (avec une **virgule** entre deux leçons), le modifier.
3. Mettre à jour la date `"maj"`. Commit.
4. Au prochain lancement de l'appli (avec internet), la leçon apparaît. 🎉

> Si l'appli affiche 😵 « Impossible de lire les leçons », c'est presque toujours
> une virgule en trop/en moins ou un guillemet oublié. Le message indique la position de l'erreur.

## Format d'une leçon

```json
{
  "id": "maths-table-8",          // identifiant unique, sans espace (sert à mémoriser les étoiles)
  "pour": ["tom"],                // ids des enfants, ou ["tous"]
  "matiere": "Maths",             // les leçons sont regroupées par matière
  "titre": "La table de 8",
  "emoji": "✖️",
  "fiche": [                      // la leçon à relire, une ligne par élément
    "# Titre",                    //   # = sous-titre
    "- une puce",                 //   - = liste à puces
    "Du texte avec du **gras**"
  ],
  "activites": [ ... ]            // les questions (voir ci-dessous), jouées dans un ordre mélangé
}
```
(Les `// commentaires` ci-dessus sont des explications : il ne faut **pas** les écrire dans le vrai fichier, le JSON ne les accepte pas.)

## Les 7 types d'activités

| Type | Exemple |
|---|---|
| **QCM** — la 1re proposition est la bonne, l'appli mélange | `{ "type": "qcm", "question": "7 × 6 ?", "choix": ["42", "48", "36"] }` |
| **Vrai / Faux** | `{ "type": "vraifaux", "affirmation": "7 × 9 = 63", "reponse": true }` |
| **Réponse à taper** — accents/majuscules ignorés | `{ "type": "saisie", "question": "Classe de « joie » ?", "reponse": ["nom", "un nom"] }` |
| **Texte à trous** — mots entre crochets | `{ "type": "trous", "texte": "Le [verbe] se conjugue.", "intrus": ["nom"] }` |
| **Associer** | `{ "type": "paires", "paires": [["7 × 3", "21"], ["7 × 5", "35"]] }` |
| **Remettre dans l'ordre** — écrire dans le bon ordre | `{ "type": "ordre", "consigne": "Du plus petit au plus grand", "elements": ["7", "14", "21"] }` |
| **Carte mémo** — l'enfant dit s'il savait | `{ "type": "carte", "recto": "7 × 7", "verso": "49" }` |

Options pour toutes les activités : `"explication"` (affichée après la réponse, 💡) et `"consigne"`.

**Consigne ≠ phrase à compléter (v1.28.0).** Pour un QCM ou une réponse à taper qui fait compléter une phrase,
écrire la consigne À PART dans `"consigne"` et seulement la phrase dans `"question"` :
`{ "type": "qcm", "consigne": "Choisis le bon pronom", "question": "… mangeons une pomme.", "choix": ["Nous", "Vous", "Ils"] }`.
L'appli affiche alors ✏️ la consigne en petit et la phrase dans un encadré coloré. Les anciennes questions écrites
d'un bloc (« Écris le mot qui manque : « de tous … » », « « La nuit … » (venir, au passé simple) ») sont découpées
automatiquement. Pour les textes à trous, paires, ordre et cartes, la consigne s'affiche aussi en petit, à part.
Pour le mode coup de pouce : `"niveau"` (1 facile, 2 moyen — par défaut, 3 difficile) et `"indice"` (🔎 montré avant le 2e essai).

Option de la réponse à taper : `"strict": true` → les accents comptent (pour la dictée, la conjugaison…). Sans elle, « cotes » = « côtés ».

## 🎨 Fiches illustrées (depuis la v1.5.0)

Chaque ligne `# Titre` de la fiche ouvre une **carte colorée**. Entre les lignes de texte, on peut glisser des
**visuels** (schémas animés, petits jeux) : ce sont des objets `{ "visuel": "…" }` dans la liste `"fiche"`.
Tous acceptent `"titre"` et `"legende"`, et leurs textes acceptent le **gras** et les `{{mots étrangers}}`.

| Visuel | À quoi ça sert | Exemple |
|---|---|---|
| `encadre` | Astuce 💡, attention ⚠️, à retenir 🧠, exemple 👀 | `{"visuel":"encadre","style":"astuce","texte":["…"]}` |
| `cartes` | Grille de cartes avec emoji | `{"visuel":"cartes","elements":[{"emoji":"🌡️","titre":"…","texte":"…"}]}` |
| `tuiles` | Petites tuiles (résultats, mots pièges) | `{"visuel":"tuiles","elements":["7 × 1 = **7**"]}` |
| `conjugaison` | Colonnes de conjugaison, terminaisons en **gras** qui s'allument | `{"visuel":"conjugaison","colonnes":[{"titre":"…","formes":["je chant**ai**"]}]}` |
| `multiplication` | Table en rangées de points (ou d'emojis avec `"emoji"`), à manipuler | `{"visuel":"multiplication","table":11,"emoji":"🧍"}` |
| `frise` | Frise chronologique | `{"visuel":"frise","elements":[{"date":"1939","emoji":"⚔️","titre":"…","texte":"…"}]}` |
| `plans` | Imparfait (bande) / passé simple (éclairs ⚡) | `{"visuel":"plans","exemples":[{"phrase":"…","bande":"…","evenements":["…"]}]}` |
| `decision` | « Dans quel cas ? » : on touche un cas, la règle s'affiche | `{"visuel":"decision","question":"…","choix":[{"si":"…","alors":"…","exemple":"…"}]}` |
| `machine` | Calcul en chaîne, l'enfant peut changer le nombre | `{"visuel":"machine","depart":41,"operations":["× 2","× 2"]}` |
| `virgule` | Tableau de numération : × 0,1 / 0,01 / 0,001 | `{"visuel":"virgule","nombre":56,"diviseurs":[10,100,1000]}` |
| `arbre` | Arbre généalogique (der / die en couleur) | `{"visuel":"arbre","niveaux":[{"titre":"…","membres":[{"emoji":"👴","mot":"{{der Opa}}","fr":"…","genre":"m"}]}]}` |
| `barres` | Barres qui se remplissent | `{"visuel":"barres","elements":[{"label":"…","valeur":8.2,"texte":"…"}]}` |
| `densite` | Carrés de 1 km² remplis d'habitants | `{"visuel":"densite","cases":[{"label":"…","points":120}]}` |
| `eprouvette` | Éprouvette graduée interactive (+ objet à plonger) | `{"visuel":"eprouvette","max":100,"unite":"mL","valeur":50,"objet":{"emoji":"🪨","nom":"caillou","volume":15}}` |
| `conversion` | Tableau de conversion d'unités | `{"visuel":"conversion","unites":["L","dL","cL","mL"],"exemples":[{"valeur":"2,5","unite":"L"}]}` |
| `balance` | Balance qui penche | `{"visuel":"balance","gauche":{"label":"…","emoji":"💧","masse":1000},"droite":{…},"unite":"g"}` |
| `flottaison` | Objets qui flottent ou coulent selon leur densité | `{"visuel":"flottaison","objets":[{"nom":"Chêne","emoji":"🪵","densite":0.7}]}` |
| `comparaison` | Deux milieux côte à côte avec des jauges | `{"visuel":"comparaison","cotes":[{"titre":"…","mesures":[{"label":"…","valeur":20,"max":35,"unite":"°C"}]}]}` |
| `liens` | Relations (alimentation, support…) avec flèches | `{"visuel":"liens","types":{…},"liens":[{"de":"…","vers":"…","type":"…","texte":"…"}]}` |
| `arrondi` | Arrondir et encadrer : le ballon ⚽ roule vers le but (nombre rond) le plus proche ; l'enfant peut taper son nombre | `{"visuel":"arrondi","exemples":["658 741","1 250"],"rangs":["dizaine","centaine","millier"]}` |
| `droite` | Droite graduée : on touche un objet, il tombe à sa place et on explique la lecture | `{"visuel":"droite","debut":500000,"fin":800000,"grande":100000,"petites":10,"points":[{"valeur":530000,"emoji":"⚽","nom":"Le ballon"}]}` |
| `posee` | Multiplication posée pas à pas (ordre de grandeur, retenues, 0 de décalage, addition) | `{"visuel":"posee","a":579,"b":64}` |
| `rangs` | Rappel : rang de chaque chiffre (classe des mille / des unités), on touche un chiffre | `{"visuel":"rangs","nombre":"658 741"}` |
| `tirs` | Mini-jeu « Tirs au but » (`"theme":"chat"` : pelote 🧶 et souris 🐭 ; `"theme":"dino"` : œuf 🥚 à sauver du T-rex 🦖 ; `"attache":true` sur un tir : réponses en écriture attachée ; `"dire"` : ce que la voix lit) : bonne réponse = BUT ⚽, mauvaise = arrêt du gardien 🧤, score comme au stade (1re proposition = la bonne) | `{"visuel":"tirs","tirs":[{"texte":"4 682 à la centaine ?","choix":["4 700","4 600"]}]}` |
| `position` | CP : « Où est le chat ? » sur / sous / devant / derrière / à côté / au-dessus / dans / entre | `{"visuel":"position","objet":"🐱","nom":"Le chat"}` |
| `gauchedroite` | CP : le chat court à gauche ou à droite (`"objet"`, `"nom"`, `"verbe"` pour changer : « La voiture tourne ») | `{"visuel":"gauchedroite"}` |
| `dizaine` | CP : boîte de 10 cases à remplir, « 10 = dix = 1 dizaine » | `{"visuel":"dizaine","objet":"🐱"}` |
| `nombres` | CP : 11 à 19 = 1 barre de 10 + des cubes, nom du nombre lu | `{"visuel":"nombres","de":11,"a":19}` |
| `calcul` | CP : + et − en images, étape par étape (objets qui arrivent / barrés) | `{"visuel":"calcul","exemples":[{"calcul":"8 - 2","emoji":"🧶","histoire":"…"}]}` |
| `son` | CP : un son (lettre script + attachée, geste, mots-images à écouter) | `{"visuel":"son","lettres":"a A","son":"a","geste":"…","mots":[{"emoji":"🐱","mot":"chat"}]}` |
| `syllabes` | CP : f + a = fa, on touche pour entendre | `{"visuel":"syllabes","consonnes":["f","n"],"voyelles":["a","i","o"]}` |
| `alphabet` | CP : lettres script → attachées | `{"visuel":"alphabet"}` |
| `codage` | CP : déplacement codé sur un quadrillage (↑ ↓ ← →) ; « ▶ Lancer le code » anime le robot, « 🎮 À moi ! » le fait piloter avec 4 flèches | `{"visuel":"codage","colonnes":6,"lignes":5,"depart":[0,4],"objet":"🐝","arrivee":{"case":[4,1],"emoji":"🌸"},"code":["↑","→"]}` |
| `croquis` | Géo : croquis d'une aire urbaine (taches de couleur du centre vers l'extérieur, grosses flèches = étalement, flèches à 2 pointes = mobilités) ; on touche une zone pour son explication, « 🙈 Cacher la légende » pour réciter | `{"visuel":"croquis","zones":[{"nom":"ville-centre","couleur":"#f4a3b4","texte":"…"}],"etalement":"…","mobilites":"…"}` |
| `dizaines` | CP (Malo) : nombres en barres de 10 + cubes ; additions étape par étape (dizaines ensemble, puis unités), voix en lettres | `{"visuel":"dizaines","exemples":["34","23 + 14"]}` |
| `imagier` | Maternelle (Elouan) : grandes images à toucher, mot + petite phrase lus ; « 👏 En morceaux » dit les syllabes | `{"visuel":"imagier","mots":[{"emoji":"🦕","mot":"le diplodocus","phrase":"…","syllabes":["di","plo","do","cus"]}]}` |
| `corpsdino` | Maternelle : dinosaure dessiné, on touche une partie (tête, cou, queue…) pour entendre son nom ; « 🎯 Jeu » : la voix demande une partie à trouver | `{"visuel":"corpsdino"}` |
| `fraction` | Fractions (Titouan) : unité en barre ou en pizza 🍕, boutons « en combien de parts ? », on touche les parts pour les colorier ; fraction écrite en étage (numérateur orange, dénominateur violet) et lue en lettres | `{"visuel":"fraction","forme":"barre","parts":5,"grisees":1,"choix":[2,3,4,5,6,10]}` |
| `droites` | Géométrie : deux droites dessinées, l'enfant devine (perpendiculaires / parallèles / ni l'un ni l'autre), puis l'équerre vérifie (petit carré d'angle droit, codage ⊥ ou //) ; « 🔄 Autre exemple » | `{"visuel":"droites","exemples":[{"type":"paralleles","noms":["m","n"],"angle":70}]}` |

Le code de chaque visuel est dans `visuels.js` (une fonction par visuel, bien commentée).

## 🔊 Audio

Depuis la v1.15.0, **plus de boutons haut-parleur partout** : la voix ne sert que là où elle fait partie de l'exercice,
et c'est toujours une **voix ElevenLabs** enregistrée à l'avance en MP3 (dossier `audio/`, liste dans `audio/index.json`) :
- **langues** : les mots étrangers (🔊 / 🐢 dans la bulle du mot) — voir plus bas ;
- **dictées** : le visuel `{"visuel": "dictee", "phrases": ["morceau 1", "morceau 2", …]}` dicte le texte morceau par
  morceau (🐢 lent = × 0,72 / 🐇 normal = × 0,9 : la voix ElevenLabs parle vite, ⏭ suivant, 🔁 tout réécouter) ;
- **CP et maternelle** (profil `"lectureAuto": true`, Ava, Malo, Elouan) : la question est lue toute seule (+ un seul 🔊 pour la réécouter),
  et les activités des sons et des nombres parlent quand on les touche.

Nom d'un MP3 français : empreinte FNV-1a de `fr|<texte lu>` (le texte après `pourLaVoix()`), comme `en|…` pour l'anglais.
S'il manque un MP3, l'appli se rabat sur la voix du téléphone et l'écrit dans la console (« MP3 manquant »).

**Fabriquer les MP3 français** (après avoir ajouté une dictée ou une leçon de CP) :
1. lister les phrases à dire et leurs empreintes, avec les fonctions de l'appli elle-même (`pourLaVoix`, `empreinte`) ;
2. les faire lire par lots (≈ 60 phrases) avec la voix « SebastienV », modèle **`eleven_multilingual_v2`** (le v4 ignore
   les pauses) : une phrase par ligne, séparées par `<break time="1.3s" />`. ⚠️ Écrire les nombres seuls en lettres
   dans le texte lu (« 10 » serait lu « ten »), « Sète » pour « sept » (sinon « septembre »), « Euh » pour « eu » ;
   le texte de l'appli ne change pas : on met alors `"dit"` à côté de `"texte"` dans la liste ;
3. déposer `outils/voix-a-decouper.json` (liens des 2 prises de chaque lot + phrases attendues) : le robot
   **Voix** (`.github/workflows/voix.yml`) télécharge, coupe aux grands silences avec `outils/decoupe_silences.py`
   (un MP3 par phrase, et il refuse s'il ne trouve pas exactement autant de morceaux que de phrases), range dans
   `audio/` et met à jour `audio/index.json`. Compte rendu : branche `statut-voix`.
4. **vérifier en écoutant… par transcription** : mettre les MP3 bout à bout (avec un silence entre deux), faire
   transcrire par ElevenLabs Scribe et comparer avec les textes attendus (c'est ainsi qu'on a repéré les nombres en anglais).

## 🇬🇧🇩🇪 Leçons de langues : écouter et répéter (depuis la v1.3.0)

1. Ajouter à la leçon `"langue": "en"` (anglais) ou `"de"` (allemand).
2. Entourer les mots étrangers de **doubles accolades**, partout (fiche, questions, choix, paires, cartes, explications) :

| On écrit | On voit | On entend |
|---|---|---|
| `{{der Vater}}` | der Vater 🔈 | « der Vater » |
| `{{he / she / it is\|he is. she is. it is.}}` | he / she / it is 🔈 | « he is. she is. it is. » |

- Dans la **fiche** et les **énoncés**, le mot devient un bouton : on le touche → il est prononcé et un petit
  **lecteur** apparaît en bas de l'écran (🔊 réécouter, 🐢 lentement, 🎤 répéter : le micro dit si c'est bien prononcé).
  Le lecteur ne bloque rien : on peut toucher le mot suivant directement ; il se range tout seul après 8 secondes.
- Dans les **QCM** et les **paires**, la bonne réponse est prononcée quand elle est trouvée.
- Une **explication** contenant `{{…}}` est lue juste après la réponse (pratique pour réentendre la phrase complète).
- Les mots étrangers sont lus avec **la voix de Papa** (clonée sur ElevenLabs, qui parle aussi anglais et allemand).
  Pour que les petits mots (he, she, we, be…) soient prononcés dans la bonne langue, chaque MP3 est généré avec une
  **amorce** (« Listen and repeat in English… he. » / « Hör gut zu und sprich nach… ich. ») puis l'amorce est coupée.
  Les MP3 sont nommés d'après l'empreinte de `langue|texte prononcé` ; sans MP3, c'est la voix du téléphone dans la bonne langue.
- Le micro (🎤) utilise la reconnaissance vocale de Chrome : il faut internet et autoriser le micro la 1re fois.

## 🌍 Coach de langues (depuis la v1.19.0)

Sur la page des leçons de **Tom, Gaby et Nanon**, un bloc **« 🌍 Coach de langues »** : un bouton par langue
(🇬🇧 anglais, 🇩🇪 allemand, 🇪🇸 espagnol). On le touche → on **parle** avec Alex dans cette langue
(conversation, jeux de rôle, devinettes, vocabulaire), sans leçon précise. On retouche le bouton pour raccrocher.

- **Niveaux 1 à 6** (descriptions dans `lecons.json` > `"coachLangues"` > `"niveaux"`) : premiers mots → petites
  phrases → petite conversation → raconter → discuter → débattre. Dès le niveau 1, la séance est réglée **dans la
  langue à apprendre** : Alex la parle le plus possible (phrases très courtes et lentes aux petits niveaux),
  le français ne sert qu'à débloquer, et il fait redire dans la langue ce que l'enfant dit en français.
- **Niveau de départ** dans le profil de l'enfant : `"coachLangues": {"en": 3, "de": 2, "es": 1}`.
  Un enfant sans `"coachLangues"` n'a pas le coach.
- **Un cran plus loin** : quand l'enfant enchaîne les réussites, Alex propose de monter d'un niveau. S'il accepte,
  Alex appelle l'outil `changer_niveau` (outil « client » ElevenLabs) : l'appli fait la fête 🚀 et garde le nouveau
  niveau **dans le téléphone** (comme les étoiles). La fois suivante, la séance reprend là.
- Agent ElevenLabs à part : « Mes Révisions – Alex, coach de langues » (`agentId` dans `lecons.json`).

## 🔁 Deuxième chance (depuis la v1.4.0)

À la fin d'un quiz, s'il y a des erreurs, l'appli enchaîne **une fois** sur les questions ratées.
Les étoiles comptent seulement le premier passage ; l'écran final dit combien d'erreurs ont été corrigées
et propose de revoir celles qui restent.

## 📦 Archiver une leçon

- **Réservé aux parents** (v1.28.0) : les boutons 📦 et 📤 n'apparaissent qu'en **mode parent** (picto à côté de l'avatar).
  En mode enfant, impossible de faire disparaître une leçon.
- Sur un **parcours**, la petite boîte 📦 à droite du titre archive **tout le parcours** d'un coup (depuis la v1.22.0).
- Dans le guide parent d'une leçon : bouton **« 📦 Archiver cette leçon »**. Elle disparaît de la liste et va dans
  **« 📦 Leçons archivées »** (en bas, replié), d'où on peut la **ressortir** 📤.
- Ce choix est gardé **dans l'appareil** (le téléphone et le PC ont chacun le leur).
- Pour archiver une leçon pour tout le monde, Papa peut ajouter `"archive": true` à la leçon dans `lecons.json`
  (on peut quand même la ressortir depuis l'appli).

## 🧒 Avatars

Dans `lecons.json`, `"avatar"` accepte un emoji (`"🦄"`) **ou** une image du dossier `avatars/`
(`"avatars/gaby.svg"` : guerrière ninja, `tom.svg` : sabre laser, `nanon.svg` : fusée, `malo.svg` : petit robot, `elouan.svg` : bébé dinosaure).

## 💻 Sur ordinateur

Même adresse que sur le téléphone : https://svaug12345.github.io/svaug12345-revisions/
La page s'élargit sur grand écran (leçons sur 2 colonnes) et se pilote au clavier :
**1 à 4** pour répondre, **Entrée** pour continuer, **Échap** pour revenir.

## 🔄 Mises à jour

`lecons.json` contient `"versionApp"` : la version minimale du moteur nécessaire. Si un appareil a gardé
un vieux `app.js`, il se met à jour et recharge tout seul. **Quand on ajoute une nouveauté au moteur
utilisée par les leçons, on augmente ce numéro en même temps que `version.js`.**

## 🎙️ Fabriquer les sons des mots étrangers (pour Claude / Papa)

Une seule amorce par langue pour tout un lot de mots (≈ 60 % de crédits ElevenLabs en moins) :

1. Générer **un** enregistrement avec la voix « Sébastien Vaug » :
   `Listen and repeat in English... we are... you are... they are... she... he.`
   (en allemand : `Hör gut zu und sprich nach... der Vater... die Mutter...`). Éviter les points **à l'intérieur**
   d'un élément (mettre des virgules), les « ... » servent de séparateurs.
2. Le faire transcrire (ElevenLabs Scribe) : on obtient le début et la fin de chaque mot.
3. `python3 outils/decoupe_lot.py lot.mp3 transcription.json elements.json audio/` coupe un MP3 par élément,
   nommé comme l'appli l'attend, et affiche « attendu / entendu » pour vérifier chaque mot.
4. Mettre à jour `audio/index.json` (la liste des empreintes).

## 🎮 Quiz

- Une **piste de course** en haut : une case par question (verte = juste, orange = raté), l'avatar avance vers 🏁.
- Chaque type de question a sa couleur et son badge (🎯 QCM, ⚖️ Vrai ou faux, ✍️ À toi d'écrire, 🧩 Complète…).
- Réponses de QCM avec pastilles **A B C D** ; gerbe d'emojis quand c'est juste ; la carte tremble quand c'est raté.
- **Séries** : 🔥 3, 🚀 5, 🏆 10 bonnes réponses d'affilée ; l'avatar saute de joie ou fait la moue.

## ✍️ Écran de lancement

Le logo **SV** (charte « SV ») se dessine comme un coup de pinceau, en partant d'en haut à droite :
la virgule, l'épingle, puis le long trait. Le tracé est exactement celui du logo, dévoilé par des masques qui suivent
la ligne médiane de chaque trait (`#lancement` dans `index.html`, `.sv-pinceau` dans `style.css`). Toucher l'écran pour passer.

## Étoiles

⭐⭐⭐ ≥ 90 % · ⭐⭐ ≥ 70 % · ⭐ ≥ 40 %. Le meilleur score est gardé dans le téléphone (chaque téléphone a ses propres scores).

## 🤖 Appli Android (Play Store)

L'appli du Play Store est une **TWA** (Trusted Web Activity) : une fenêtre Chrome plein écran, sans barre d'adresse, qui ouvre `https://baiji.fr/svaug12345-revisions/`. Elle ne contient ni les leçons ni le code du jeu.

| Je veux…                                   | Ce qu'il faut faire                                     | Passage par Google ? |
|--------------------------------------------|---------------------------------------------------------|----------------------|
| ajouter / corriger une leçon, un son, le code | `git push` comme d'habitude                            | ❌ non, visible tout de suite |
| changer le texte ou les captures de la fiche Play | modifier `fastlane/metadata/android/fr-FR/` puis push | ✅ par le robot      |
| changer le nom, l'icône, les couleurs de l'appli | modifier `android/` puis push                       | ✅ par le robot      |

**Le robot** (`.github/workflows/play-store.yml`) construit le `.aab` signé, le dépose dans « Releases » et, si le secret `PLAY_SERVICE_ACCOUNT_JSON` existe, l'envoie sur le Play Store (piste `internal` par défaut, ou au choix depuis Actions > Play Store > Run workflow). Son compte rendu est écrit dans `statut.json` sur la branche `statut-play`.

**Secrets du dépôt** (Settings > Secrets and variables > Actions) :
- `ANDROID_KEYSTORE_BASE64` / `ANDROID_KEYSTORE_PASSWORD` : la clé d'envoi (alias `revisions`). **À garder précieusement hors du dépôt.**
- `PLAY_SERVICE_ACCOUNT_JSON` : la clé du compte de service Google autorisé à publier.

**Lien appli ↔ site** : `https://baiji.fr/.well-known/assetlinks.json` (dépôt `svaug12345.github.io`) doit contenir les empreintes SHA-256 de la clé d'envoi ET de la clé de signature Google Play (Play Console > Intégrité de l'appli). Sinon l'appli affiche une barre d'adresse.

- Identifiant : `io.github.svaug12345.revisions`
- Confidentialité : `https://baiji.fr/svaug12345-revisions/confidentialite.html`

**Piste et testeurs** : `fastlane/publication.json` dit où va chaque nouvelle version (`internal`, `alpha` = test fermé, `production`) et quels groupes Google peuvent tester. Le robot inscrit ces groupes lui-même (`outils/testeurs_play.py`).

## 🎧 Alex, le coach vocal (depuis la v1.7.0)

Sur une leçon qui a `"assistant": true`, une pastille discrète « 🎧 Alex » (à droite du titre) permet de parler avec un coach (agent ElevenLabs, voix « Alexandre – Calm, Warm »). Il répond aux questions, interroge l'enfant une question à la fois, donne des exemples concrets et des astuces pour retenir.

- **Un seul agent** pour toutes les leçons : son identifiant est dans `lecons.json` (rubrique `"assistant"`). À chaque appel, l'appli lui envoie en « variables dynamiques » le prénom, l'âge (`"age"` dans `enfants`), la matière, le titre, la fiche et le quiz. Ajouter une leçon avec `"assistant": true` suffit : rien à créer chez ElevenLabs.
- **Réglages de l'agent** (ElevenLabs) : conversations enregistrées et consultables dans ElevenLabs (Agents > Mes Révisions – Alex > Conversations), sans limite de durée, aucune restriction de site (la liste « sites autorisés » d'ElevenLabs faisait refuser tous les appels depuis l'appli), 30 appels/jour, 2 en même temps, 10 min par appel.
- Pour l'instant : les 9 leçons de Gaby.

## 📅 Date d'ajout d'une leçon

`"ajoutee": "2026-10-26"` (format AAAA-MM-JJ) après `"emoji"` : affichée discrètement (« ajoutée le 26 oct. ») dans la liste et sur la fiche. À modifier à la main si besoin ; sans ce champ, rien ne s'affiche.

## 📱 Tablette (depuis la v1.8.0)

Tout est dans `style.css`, section « TABLETTE ET ORDINATEUR » :
- **Tablette en portrait** (≥ 700 px de large et ≥ 600 px de haut) : textes plus grands (18 px de base sur écran tactile), profils en grandes cartes centrées, matières rangées sur 2 colonnes, réponses du quiz sur 2 colonnes.
- **Tablette en paysage** (≥ 1024 px) : les 5 profils sur une ligne, matières sur 3 colonnes, et la fiche de leçon à gauche avec une **colonne d'actions toujours visible** à droite (Alex, « C'est parti », archiver).
- Un téléphone tourné en paysage garde la mise en page téléphone (il est trop bas).

## 🍀 Mode « coup de pouce » (depuis la v1.10.0)

Pour un enfant qui a besoin d'enchaîner les réussites (aujourd'hui : Titouan). Dans `lecons.json`, sur l'enfant :
`"coupDePouce": true`, `"questionsParManche": 10`, et `"conseilsAlex": "…"` (consignes envoyées à Alex à chaque appel).
- **Manches courtes**, du plus facile au plus difficile (selon le `"niveau"` des questions, mélangées à l'intérieur d'un niveau).
- **2e essai** après une erreur : « Presque ! Essaie encore », avec l'`"indice"` de la question ; la bonne réponse n'est pas dévoilée. Réussi au 2e essai = réussi.
- Ses leçons commencent par un **🧰 Rappel** des bases et des questions d'échauffement (niveau 1).

## 🧩 Parcours : une leçon en petits modules (depuis la v1.11.0)

**4 étapes au maximum par parcours** (depuis la v1.22.0) : au-delà, faire un 2e parcours (« Les sons » puis
« Encore des sons »). Si un parcours en a quand même plus, l'appli l'affiche sur plusieurs lignes de 4.

Une grosse leçon peut être découpée en **modules** courts (5 à 8 questions) : ce sont des leçons normales avec en plus
`"parcours": "Arrondir et encadrer"` et `"etape": 1, 2, 3…`. La liste les montre comme un **chemin d'étapes** (⚽ 1 → 2 → 3 → 🏆) :
étape réussie en vert ✔, prochaine étape qui clignote, trophée allumé quand tout est fini. En fin de quiz, un bouton
**« Étape suivante »** enchaîne directement sur le module suivant. Chaque module de Titouan finit par un mini-jeu « Tirs au but ».

## 🔊 Lecture à voix haute et confort de lecture (depuis la v1.12.0)

Options d'un enfant dans `lecons.json` :
- `"lectureAuto": true` (CP) : la question est lue toute seule par la voix ElevenLabs, avec UN bouton 🔊 pour la réécouter.
- `"vitesseVoix": 0.75` : vitesse de lecture des MP3 pour ce profil (défaut 0,9 ; ne pas descendre sous 0,7, la voix devient métallique) ; `"pauseVoix": 600` : silence en ms entre la question et les réponses (défaut 250).
  Sur une question : `"dire"` = ce qui est lu à la place du texte, `"lireChoix": false` = ne pas lire les réponses
  (quand la question teste justement la lecture).
- (`"lectureAudio"`, qui mettait des 🔊 et 🔈 partout avec la voix du téléphone, n'existe plus depuis la v1.15.0.)
- `"voixLente": true` (depuis la v1.17.1, Elouan) : utilise les MP3 **ralentis à l'avance** du dossier `audio/lent/`
  (même nom que l'original, liste dans `audio/lent/index.json`), étirés avec ffmpeg sans changer la hauteur de la voix :
  `ffmpeg -i audio/<h>.mp3 -af rubberband=tempo=0.72 -ac 1 -b:a 96k audio/lent/<h>.mp3`. Plus naturel que de trop
  baisser `vitesseVoix`. Sans version lente, la normale est utilisée. **Après une nouvelle leçon d'Elouan : refaire ses versions lentes.**
- `"lectureFacile": true` : police Lexend, lettres et lignes plus espacées, mots importants surlignés.
- `"orthographeSouple": true` : une réponse tapée avec une petite faute est acceptée (on vérifie la compréhension, pas l'orthographe).

⚠️ Ce fichier est public : on y décrit des **aménagements**, jamais un diagnostic.

## 📸 Envoyer une leçon en photo (depuis la v1.13.0)
En bas de la liste des leçons d'un enfant, le bouton **« 📸 Envoyer une nouvelle leçon »** permet de
prendre la leçon en photo (une photo par page, jusqu'à 8), de choisir la matière et d'ajouter un petit mot.
Les photos sont réduites dans le téléphone (≈ 400 Ko chacune) puis envoyées.

**Le trajet d'une photo :**
1. l'appli envoie les photos à la **boîte aux lettres** : un Cloudflare Worker (`worker/envoi.js`), gratuit ;
2. le Worker vérifie le **code famille** puis range la demande dans le dépôt **privé**
   `svaug12345/revisions-demandes`, en un seul commit :
   `demandes/<enfant>/<date-heure>/demande.json` + `photo-1.jpg`, `photo-2.jpg`…
   (jamais dans ce dépôt-ci, qui est public : les photos y seraient visibles par tous) ;
3. ⚡ **tout de suite** (depuis la v1.21.0) : ce dépôt privé lance son robot « Leçon immédiate »
   (`.github/workflows/lecon-immediate.yml` de `revisions-demandes`) : Claude Code, payé avec les crédits de
   l'API Claude, lit les photos et écrit la leçon dans `lecons.json` (même style que les autres, réglages de l'enfant) ;
4. le robot vérifie (JSON valide, code intact), augmente la version, publie sur `main` : la leçon est en ligne
   quelques minutes après l'envoi. Les photos sont effacées et Papa reçoit une notif ✅ (ou ⚠️ si ça a raté :
   la demande est alors reprise au passage de 20 h).

**Réglages :**
- `lecons.json` → `"envoi": { "url": "https://mes-revisions-envoi.<sous-domaine>.workers.dev", "delai": "quelques minutes", "heure": "20 h", "contact": "Seb" }`
  (adresse vide = bouton caché ; `delai`, `heure` et `contact` s'affichent dans l'encadré ⚡ de l'écran d'envoi et de confirmation) ;
- le Worker est mis en ligne par le robot `.github/workflows/worker.yml` (onglet Actions > « Boîte aux lettres ») ;
  il a besoin de 4 secrets : `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, `DEMANDES_TOKEN`, `CODE_FAMILLE` ;
- compte rendu du robot : `statut.json` sur la branche `statut-worker` ;
- pour changer le code famille : modifier le secret `CODE_FAMILLE` puis relancer le robot
  (les téléphones redemanderont le nouveau code au prochain envoi).

**Pour Claude — « traite les demandes » :** ouvrir `svaug12345/revisions-demandes`, prendre chaque
`demande.json` au statut « à traiter », lire les photos, créer les leçons (modules courts, `"ajoutee"` = date
d'envoi, réglages de l'enfant : coup de pouce, lecture facile, passions…), puis dans le dépôt privé passer
le statut à « traitée » avec les `id` des leçons créées et supprimer les photos.

**Sans photo** (depuis la v1.22.0) : on peut aussi simplement **décrire le besoin** (« la table de 7 pour jeudi,
il confond 7 × 6 et 7 × 8 », au moins 10 caractères) ; Claude crée alors la leçon de toutes pièces
(`"source": "description"` dans `demande.json`).

## ➕ Ajouter un élève depuis l'appli (depuis la v1.22.0)
Sur l'accueil, la carte **« ➕ Ajouter un élève »** ouvre un formulaire : prénom, âge, classe, avatar, couleur,
passions, copains, points forts, difficultés, et ce que le parent aimerait.
- Le profil est gardé **dans l'appareil** (`localStorage`, clé `revisions-eleves`) et envoyé à la boîte aux lettres,
  qui le range dans le dépôt **privé** : `eleves/<id>.json` (id = prénom + 4 caractères, ex. `lea-7k2f`).
  Ces infos ne vont **jamais** dans `lecons.json` (public).
- Ses leçons sont des leçons normales avec `"pour": ["lea-7k2f"]`. Claude lit le profil pour les personnaliser
  (exemples tirés des passions, prénoms des copains dans les problèmes, niveau de la classe, coup de pouce).
- Réglages déduits de la classe : maternelle et CP -> questions lues à voix haute, manches courtes, 2e essai ;
  consignes pour Alex fabriquées à partir du profil.
- « ✏️ Modifier le profil » en bas de sa page ; son **code** y est affiché pour le **retrouver sur un autre
  téléphone** (« 📲 Déjà créé sur un autre téléphone ? » dans le formulaire). Papa reçoit une notif à chaque nouvel élève.

## ⏳ En attendant la leçon (depuis la v1.23.0)
- Après un envoi, une carte **grisée « ⏳ en préparation »** apparaît dans la liste, dans sa matière. La toucher
  **actualise** sans quitter la page. Elle disparaît dès que la vraie leçon arrive : le robot écrit dans chaque leçon
  créée `"demande": "<nom du dossier de la demande>"` (date + 4 caractères, rien de personnel), que l'appli compare
  avec le nom renvoyé par la boîte aux lettres. Secours : une nouvelle leçon pour cet enfant après 15 min, ou 24 h écoulées.
- Une leçon dont on a demandé un **ajustement** porte un badge 🛠️ (et un bouton « Actualiser ») jusqu'à ce que son contenu change.
- **Actualiser la page** ramène au même écran (liste ou leçon) au lieu de l'accueil, pendant 2 h.
- Message affiché : « Nos meilleurs analystes préparent la leçon, actualise d'ici 10 minutes » (`"envoi" > "delai"`).
- 📦 **Archiver = toute la série** : depuis la page d'une étape, le bouton archive le parcours entier ; les archives
  montrent une ligne par série, qu'on ressort en entier. Les leçons simples ont aussi leur 📦 dans la liste.

## 👪 Mode parent (depuis la v1.24.0 ; pour tous les enfants depuis la v1.25.0)
Le petit bouton **parent** (deux silhouettes) à côté de l'avatar (en haut à droite) l'allume ou l'éteint ;
l'en-tête devient violet.
**Le mode enfant est le mode par défaut** (v1.27.0) : le mode parent s'éteint en revenant à l'accueil,
en changeant d'enfant et à la réouverture de l'appli.
- **Liste des leçons** : tableau de bord (leçons révisées cette semaine, étoiles, bilans faits ensemble) et
  **« 🎯 À revoir en priorité »** (points « à revoir » au dernier bilan, leçons jamais faites, scores < 70 %).
  Chaque leçon affiche son dernier bilan (« 👪 5/7 sues le 11 nov. »).
- **Page d'une leçon** = **guide pour faire réciter en 10 min** : 🎯 l'essentiel, 🔁 ce qui a coincé au dernier quiz
  (les questions ratées sont maintenant gardées avec le score), 🗣️ questions à poser (réponse cachée, puis
  ✅ Sait / 🤏 Hésite / ❌ À revoir), 📋 bilan + conseil, ⚠️ pièges, 💡 si elle bloque, 🎲 défi à faire ensemble,
  la fiche de l'enfant repliée, et « 🧒 Lui passer le téléphone » (lance le quiz en mode enfant).
- Contenu : bloc `"parent"` de la leçon : `{"duree": "10 min", "essentiel": […], "questions": [{"q": "…", "r": "…"}],
  "pieges": […], "aide": […], "defi": "…"}`. Sans ce bloc, le guide est fabriqué à partir des titres de la fiche
  et des questions du quiz (avec leurs réponses).

## 🎮 Jeu caché « La Tour » (depuis la v1.25.0)
Toucher **3 fois** le titre « Leçons de … » ouvre un jeu : lâcher des blocs pile sur la tour (ce qui dépasse est coupé).
Le temps se gagne en révisant (v1.28.0) : **1 minute** par **nouvelle** leçon ou nouvelle étape de parcours réussie
(≥ 1 ⭐) — refaire une leçon déjà réussie ne rapporte rien. Quand **tout** est fait : **3 minutes**, une dernière fois,
puis plus rien jusqu'à l'arrivée d'une nouvelle leçon. Un bouton **🎮 Jouer à La Tour** apparaît à la fin d'un quiz
s'il reste du temps. Si le temps s'écoule pendant une partie, elle n'est **pas coupée** : bandeau « 🏁 Dernière partie
avant la reprise », puis retour aux révisions quand la tour tombe. L'écran de fin garde ses boutons inactifs 1,5 s (anti-clics en rafale). Le meilleur score est gardé par enfant
(clé `revisions-jeu` du stockage de l'appareil).

## 🧒 Profil d'un enfant
Toucher l'**avatar** en haut à droite ouvre son profil. Pour les enfants de la famille (`lecons.json`), on peut
compléter passions, copains, points forts, difficultés et envies : gardé dans l'appareil et envoyé au dépôt privé
(`eleves/<id>.json`) pour personnaliser ses prochaines leçons (prénom, âge et réglages restent ceux de `lecons.json`).

## 🛠️ Demander un ajustement (depuis la v1.22.0)
Sur la fiche d'une leçon, **« 🛠️ Demander un ajustement »** : plus facile, plus difficile, plus de questions,
plus court, plus d'exemples, avec ses passions, corriger une erreur, et/ou un texte libre.
La demande va dans `ajustements/<enfant>/…json` du dépôt privé et le robot « Leçon immédiate » **modifie la leçon
tout de suite** (même `id` : les étoiles sont gardées), puis notif 🛠️ à Papa. À la différence des remarques 💬,
qui restent un simple signalement pour le récap du soir.

## 💬 Remarques sur une leçon (depuis la v1.14.0)
Une petite bulle 💬 en bas de chaque bloc de fiche et en haut de chaque question. On la touche, on choisit un
motif (😵 trop difficile, 🐞 une erreur, 🤔 je ne comprends pas, 😴 trop long, 😍 j'adore) et/ou on écrit un mot.
La remarque part vers la boîte aux lettres avec **l'endroit exact** (leçon, numéro et titre du bloc ou de la
question) et arrive dans le dépôt privé : `remarques/AAAA-MM-JJ/HHMM-<enfant>-xxxx.json` (statut « nouvelle »).
Les bulles n'apparaissent que si `"envoi.url"` est réglé (même code famille que pour les photos).

## 🌙 Passage du soir (20 h)
Chaque soir, une tâche planifiée de Claude :
1. reprend les photos que le robot « Leçon immédiate » n'a pas pu traiter, fabrique les voix (dictées, CP) et
   jette un œil aux leçons publiées dans la journée ;
2. rassemble les nouvelles remarques dans un **ticket récapitulatif** du dépôt privé `revisions-demandes`
   (sans rien corriger) — Papa répond dans le ticket (« corrige la 2 ») et c'est appliqué au passage suivant ;
3. envoie une notification sur le téléphone de Papa.
À tout moment : dire à Claude **« vas-y, mets à jour »** pour lancer ce passage tout de suite.
Les consignes détaillées sont dans `CLAUDE.md` du dépôt privé.
