<p align="center"><img src="assets/banner.svg" alt="PrintHub, gestion d'impressions 3D" width="100%"></p>

<p align="center">Un tableau de bord pour suivre vos impressions 3D, vos bobines et vos coûts.<br>Sans compte, sans installation.</p>

<p align="center"><a href="https://frenchguyy.github.io/printhub-web/"><img src="assets/ouvrir.svg" alt="Ouvrir PrintHub" height="48"></a></p>

<p align="center"><img src="assets/tableau-de-bord.png" alt="Tableau de bord : impression en cours à 64 %, suite de la file, stock de filament et totaux du mois" width="100%"></p>

## Ce que fait PrintHub

| Section | Contenu |
| --- | --- |
| **Tableau de bord** | Avancement estimé, heure de fin, filament, coût et temps machine du mois |
| **Bibliothèque** | Import STL, OBJ, 3MF et G-code, avec poids et durée lus dans le G-code, par glisser-déposer ou par bouton. Recherche par mots et par tags combinés, filtres (favoris, moins d'une heure, moins de 20 g, assez de filament…) et tags suggérés. Alerte si la hauteur du G-code ne correspond pas à celle du modèle. Réglages de découpe expliqués en français simple, avec des conseils selon la bobine, la buse et le plateau. Recherche en ligne sur Printables, MakerWorld, Thingiverse, Cults3D et Yeggi. Plusieurs découpages d'un même modèle gardés et comparés (durée, poids, coût, réglages). Contrôle du mode « Par objet » des projets 3MF. Lecture et comparaison des profils d'Elegoo Slicer (`.json` ou `.zip`) |
| **Impressions** | Estimation du filament et du coût, électricité comprise, file d'attente à réordonner. Projets à plusieurs plaques, avec une bobine par plaque et un rappel pour vider le plateau. Une bobine par filament quand une plaque en utilise plusieurs |
| **Filament** | 25 matières et variantes (PETG rapide, PLA soie, TPU rapide…), stock par bobine, pesée sur balance, alerte au seuil de votre choix quand il reste peu de fil |
| **Historique** | Réussites et échecs avec leur raison, résumé par période |

## Huit ambiances

Les **Paramètres** (icône crantée) changent l'apparence, et votre choix est mémorisé. **Ma bobine** prend toute seule la couleur du filament utilisé. La police se choisit à part, parmi dix : Origine, Futuriste, Technique, Ronde, Très lisible, Atelier, Affiche, Livre, Code et celle de votre système.

| Cyan | Néon |
| --- | --- |
| <img src="assets/ambiance-cyan.png" alt="Ambiance Cyan"> | <img src="assets/ambiance-neon.png" alt="Ambiance Néon"> |
| **Night City** | **Synthwave** |
| <img src="assets/ambiance-night-city.png" alt="Ambiance Night City"> | <img src="assets/ambiance-synthwave.png" alt="Ambiance Synthwave"> |
| **Jour** | **Plan technique** |
| <img src="assets/ambiance-jour.png" alt="Ambiance Jour, claire"> | <img src="assets/ambiance-plan-technique.png" alt="Ambiance Plan technique, papier bleu quadrillé"> |
| **Terminal** | **Ma bobine** |
| <img src="assets/ambiance-terminal.png" alt="Ambiance Terminal, lettres vertes sur fond noir"> | <img src="assets/ambiance-ma-bobine.png" alt="Ambiance Ma bobine, ici avec une bobine orange"> |

## Aperçu

| Bibliothèque | Filament |
| --- | --- |
| <img src="assets/bibliotheque.png" alt="Bibliothèque de modèles"> | <img src="assets/filament.png" alt="Stock de bobines"> |
| **Impressions** | **Historique** |
| <img src="assets/impressions.png" alt="Nouvelle impression et file d'attente"> | <img src="assets/historique.png" alt="Historique des impressions réussies et échouées"> |

<sub>Captures réalisées avec des données d'exemple.</sub>

## Vos données restent chez vous

PrintHub enregistre tout dans votre navigateur, sur votre appareil. Vos données ne sont envoyées nulle part, et la page ne charge rien depuis d'autres sites. La recherche en ligne ouvre le site choisi dans un nouvel onglet : il reçoit seulement les mots cherchés. Dans les Paramètres, **Sauvegarde** exporte vos données dans un fichier et permet de les reprendre ailleurs : pensez à l'utiliser de temps en temps, car effacer les données du navigateur efface aussi celles de PrintHub.

## Compatibilité

Fonctionne sur ordinateur (Mac, Windows, Linux), dans un navigateur récent. Conçu pour l'**Elegoo Centauri 2**, utilisable avec d'autres imprimantes. Lit les G-codes d'Elegoo Slicer, OrcaSlicer, PrusaSlicer et Cura. PrintHub ne se connecte pas à l'imprimante : l'avancement est calculé à partir de l'heure de lancement et de la durée prévue.

## Composants utilisés

PrintHub contient une copie de ces projets libres, dans le dossier `lib/`, avec leurs licences :

- [three.js](https://threejs.org) r128 pour l'affichage 3D (licence MIT)
- Les polices Sora, Manrope, Chakra Petch, Space Grotesk, IBM Plex Sans, Nunito, Atkinson Hyperlegible Next, Barlow, Unbounded, Figtree, Fraunces, Source Serif 4 et JetBrains Mono (SIL Open Font License)

## Licence

PrintHub est distribué sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager gratuitement pour un usage non commercial, en joignant cette licence et la mention de l'auteur. **Le vendre ou l'utiliser pour une activité commerciale n'est pas autorisé** sans l'accord de l'auteur. Il est fourni sans garantie. Seul le texte de la licence fait foi.

Les composants du dossier `lib/` gardent leur propre licence. Les versions publiées avant ce changement de licence, le 14 décembre 2026, restent sous licence MIT.
