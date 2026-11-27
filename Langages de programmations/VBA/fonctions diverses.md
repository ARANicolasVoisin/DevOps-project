# Fonction diverses

## Table des matières 

- [Fonction diverses](#fonction-diverses)
  - [Table des matières](#table-des-matières)

## Définir une valeur en texte dans une case 

```vb
function definirValeur(
  workbook: ExcelScript.Workbook,
  nomCellule: string,
  valeur: string
) {
  workbook
    .getNamedItem(nomCellule)
    .getRange()
    .setValue(valeur);
}
```

## Insérer une valeur sans supprimer le contenu de la case

```vb
function ajouterValeur(
  workbook: ExcelScript.Workbook,
  nomCellule: string,
  valeur: string
) {
  const cellule = workbook
    .getNamedItem(nomCellule)
    .getRange();

  const contenuActuel = cellule.getText();

  cellule.setValue(contenuActuel + " " + valeur);
}
```

## Insérer une image sur une cellule complète 

```vb
function definirImage(
  workbook: ExcelScript.Workbook,
  nomCellule: string,
  imageBase64: string
) {
  const cellule = workbook
    .getNamedItem(nomCellule)
    .getRange();

  // Retirer l'en-tête data:image/...;base64,
  const base64 = imageBase64.includes(",")
    ? imageBase64.split(",")[1]
    : imageBase64;

  const feuille = cellule.getWorksheet();

  // Ajouter l'image dans la feuille
  const image = feuille.addImage(base64);

  // Positionner la signature sur la cellule nommée
  image.setLeft(cellule.getLeft());
  image.setTop(cellule.getTop());

  // Adapter la signature à la zone
  image.setWidth(cellule.getWidth());
  image.setHeight(cellule.getHeight());
}
``` 

## Insérer une image en laissant voir le texte 

```vb
function ajoutImage(
    workbook: ExcelScript.Workbook,
    nomCellule: string,
    imageBase64: string
) {
    // Récupérer la cellule ou plage nommée
    const cellule = workbook
        .getNamedItem(nomCellule)
        .getRange();

    // Ne rien faire si aucune image n'est fournie
    if (!imageBase64 || imageBase64.trim() === "") {
        return;
    }

    // Power Apps peut envoyer :
    // data:image/png;base64,iVBORw0...
    // On conserve uniquement la partie Base64
    const base64 = imageBase64.includes(",")
        ? imageBase64.split(",")[1]
        : imageBase64;

    // Récupérer la feuille
    const feuille = cellule.getWorksheet();

    // Ajouter l'image
    const image = feuille.addImage(base64);

    // Dimensions de la zone
    const largeurCellule = cellule.getWidth();
    const hauteurCellule = cellule.getHeight();

    // Réserver de la place pour le texte déjà présent
    // Exemple : "Signature :"
    const hauteurTexte = 20;

    // Marges autour de la signature
    const marge = 5;

    // Positionner l'image sous le texte
    image.setLeft(
        cellule.getLeft() + marge
    );

    image.setTop(
        cellule.getTop() + hauteurTexte
    );

    // Adapter l'image à l'espace disponible
    image.setWidth(
        Math.max(
            1,
            largeurCellule - (marge * 2)
        )
    );

    image.setHeight(
        Math.max(
            1,
            hauteurCellule - hauteurTexte - marge
        )
    );
}
```

## Cocher ou non une case 

```vb
function symboleCase(estCochee: boolean): string {
  return estCochee ? "☒" : "☐";
}
```
