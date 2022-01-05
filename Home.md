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

Plugin installieren (in meinen Fall)

``
