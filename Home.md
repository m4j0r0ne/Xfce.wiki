# Vorwort

Hallo,

ich schreibe hier ein kleines Wiki zu mein XFCE Customizing. Ich werde aber nicht bei allen ins Detail
gehen das wäre dann zu viel.

Ich verlinke immer die Seiten zu dem Tool, das man sich das dann genau anschauen kann.

Ich werde auch meine ganzen Config Dateien, Srcipte, etc. mit hochladen.

Ich werde das Wiki natürlich versuchen immer zu erweitern und auf den neusten Stand halten.

In diesen Sinne viel Spaß beim basteln und viel Erfolg.

**Bitte macht immer Backup´s sollte mal was schief gehen. Gemäß den Sprichwort kein Backup kein Mitleid :D** 

## Discord

Solltet ihr noch Fragen oder irgendwelche anliegen Lob / Kritik dann besucht mich einfach auf mein Discord Server.


[Join m4j0r.one Discord Server](https://discord.com/invite/7AaVqVnwXc)



# Themes

Ich bin totaler Dracula Theme Fan!

Download:
[ Hier bekommst du für alles ein Dracula Theme von GTK bis Spotify](https://draculatheme.com)

Theme Aktivieren:

Einstellungen -> Erscheinungsbild -> Hinzufügen die Datei heraussuchen wo du sie gespeichert hast und Öffnen.

![](http://511401731.swh.strato-hosting.eu/wiki/images/theme.png)

Dann solltest du das Theme in der Liste deiner Installierten Themes sehen. 

Nur noch anwählen fertig. 

Und genau so machst du das auch mit Icons, GTK Theme etc.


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

## Xfce Genmon Plugin + Scripts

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

# Picom mit Blur Effekt

![](http://511401731.swh.strato-hosting.eu/wiki/images/blur.png)

Xfce Standard Compositor Deaktivieren (Einstellungen -> Feineinstellung der Fensterverwaltung).

![](http://511401731.swh.strato-hosting.eu/wiki/images/compositor.png)

Picom Installieren. # Ich benutze Linux Manjaro bei anderen nicht auf Arch basierenden Distributionen muss das Paket anders installiert werden.

`pamac install picom-ibhagwan-git`

Nun müssen wir die Picom config noch an den richtigen Ort Kopieren. Hier gilt wieder sollte das Verzeichnis noch nicht angelegt sein dann bitte anlegen.

`mkdir ~/.config/picom`

Dann nur noch Kopieren.

`cp /etc/xdg/picom.conf /home/user/.config/picom`

Die gerade kopierte picom.conf muss nun angepasst werden.

`nano ~/.config/picom/picom.conf`

danach suchen wir die Zeile 63 und tragen bei `blur-method = "dual_kawase";` ein.
Die Datei kann natürlich noch viel mehr angepasst werden aber das würde nun zu weit gehen :D

![](http://511401731.swh.strato-hosting.eu/wiki/images/picom.png)

Danach speichern und starten picom.

`picom --experimental-backends --config .config/picom/picom.conf`

Dann sollte man ein schönen Blur Effekt und noch vieles mehr haben, die Intensität kann man natürlich in der picom.conf nach seinen wünschen Anpassen.

# Cava Sound Visualisirung

![](http://511401731.swh.strato-hosting.eu/wiki/images/cava.png)


Installation:

`pamac install cava`

Config nach seinen wünschen anpassen mit den Editor deiner Wahl:

`nano ~/.config/cava/config`

Starten:

`cava`

Für Detailliertere Informationen über cava und dessen Konfiguration:

[Findest du hier](https://github.com/karlstav/cava)

# Dunst Notification

![](http://511401731.swh.strato-hosting.eu/wiki/images/dunst.png)

Da mir die Standard Notification von XFCE nicht gefällt und man die nicht wirklich gut anpassen kann besonders auf Multi Monitor Systemen nutze Ich Dunst der ist super Anpassbar etc.


Installation:

`sudo pacman -S dunst`

Konfiguration:

`nano ~/.config/dunst/dunstrc`

Bevor du Dunst startest solltest du aber den Standard Notification Dienst ausschalten.

Einstellungen -> Benachtichtigungen -> Auschalten

Starten:

`dunst -config ~/.config/dunst/dunstrc`

Für Detailliertere Informationen über Dunst und dessen Konfiguration:

[Findest du hier](https://dunst-project.org)

