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

Dann sollte man ein schönen Blur Effekt und noch vieles mehr haben, die Intensität kann man natürlich alles in der picom.conf nach seinen wünschen Kofigurieren.


