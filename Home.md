Welcome to the pdf-games wiki!

Here you can find information about the different games and tipps on how to program something similar yourself.

## Adobe Settings
To have the optimal user experiences some settings of the PDF reader might need to be changed.
Besides activating the JavaScript execution on the used document the following settings need to be changed:

### Enable JavaScript
- Modify - Settings - JavaScript - Activate Acrobat JavaScript
    - Bearbeiten - Einstellungen - JavaScript - Acrobat JavaScript aktivieren

### Disable Coloring Overrides
- Modify - Settings - Formula - Show bordercolor for fields at mousecontact
    - Bearbeiten - Einstellungen - Formulare - Randfarbe für Felder bei mauskontakt anzeigen

## Known Issues
If the user tries to click on text, it is possible to get a _floating_ cursor, meaning a line is shown as if the user could input
text but in reality the user can not. Sadly the range to get such a cursor is rather large and therefore not totally uncommon.
This might fixable with the right settings for the PDF viewer, but was not further examined.

## Additional Information

Each wiki page related to a game implementation uses a .gif to easily display the visualization. To create these .gifs [ScreenToGif](https://www.screentogif.com) was used.

Since one goal of this project was to exhaust the capabilities of PDFs in terms of games, one might see a connection to
[3D models in PDFs](https://helpx.adobe.com/de/acrobat/using/displaying-3d-models-pdfs.html).