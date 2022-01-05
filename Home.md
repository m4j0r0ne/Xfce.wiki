# Xfce4 Panel
![](http://511401731.swh.strato-hosting.eu/wiki/images/xfce4-panel.png)

In das Verzeichnis wechseln wo sich die gtk.css befindet, sollte sie noch nicht angelegt sein muss das gemacht werden.

`cd ~/.config/gtk-3.0/`

sollte sie noch nicht vorhanden sein
`touch gtk.css`

gtk.css Editieren.
`nano gtk.css`

Diesen inhalt einfügen
`.xfce4-panel {
	border-radius: 15px;
}`

Speichern und Panel neustarten.

`xfce4-panel -r`

# XFCE Genmon + Script

Plugin installieren:

`pamac install xfce4-genmon-plugin-git`

Genmon Script herunterladen:

`git clone https://github.com/xtonousou/xfce4-genmon-scripts`

Script in die Leiste einbinden:

Panel Rechtsklick -> Leiste ->Leisteneinstellung -> Objekt -> Hinzufügen

![](http://511401731.swh.strato-hosting.eu/wiki/images/genmon.png)

Allgemeine gemein Überwachung -> Hinzufügen 

![](http://511401731.swh.strato-hosting.eu/wiki/images/genmon1.png)

Bei befehl kommt nun das Script deiner Wahl hinein. Zeitraum in (s) das ist der Aktualisierungs Zeitraum.

Speichern!

![](http://511401731.swh.strato-hosting.eu/wiki/images/genmon2.png)

Fertig.

![](http://511401731.swh.strato-hosting.eu/wiki/images/genmon3.png)

