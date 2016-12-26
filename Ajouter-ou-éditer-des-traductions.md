Nous utilisons la librairie javascript [Gettext](https://sourceforge.net/projects/jsgettext.berlios/).
La classe `TranslationProvider` crée une instance de cette librairie et utilise le fichier JSON contenant les traductions obtenu sur base de la langue préférée de l'appareil.

## Comment sont générés les fichiers JSON avec les traductions ?
- Nous utilisons POEdit pour
  * analyser notre code source et extraire les traductions
  * générer des fichiers .PO 
- Nous utilisons [po2json](https://www.npmjs.com/package/po2json) pour
  * convertir les fichiers .PO en .JSON

Il suffit de lancer 
`npm run build-translation`