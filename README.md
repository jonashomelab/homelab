# homelab
Mein Lern- und Praxis Tagebuch für den IT-Quereinstieg
## Macbook Air M5 Einrichtung

- Homebrew installiert, damit PowerShell 7, Azure CLI, VS Code, Python, git
- SSH-Schlüssel erzeugt (`ssh-keygen -t ed25519`) und bei GitHub hinterlegt, damit ich mich ohne Passwort, aber sicher mit dem Mac verbinden kann.
- Ubuntu Server 26.04 LTS in UTM installiert, per `sudo apt update && sudo apt upgrade -y` aktuell gehalten und sauber mit `sudo shutdown now` heruntergefahren statt das Fenster einfach zu schließen.
- Mit command s gespeichert.
## GitHub
- Account "jonashomelab" angelegt, Zwei-Faktor-Anmeldung (Google Authenticator) aktiviert, E-Mail-Adresse auf privat gestellt.
- Öffentlichen SSH-Schlüssel hinterlegt, damit ich mich ohne Passwort, aber sicher mit GitHub verbinde.
- Repository "homelab" erstellt und per `git clone` auf den Mac geholt.
- Mit `git add`, `git commit` und `git push` die erste Änderung hochgeladen.
```bash 
git add README.md
git commit -m "GitHub-Einrichtung dokumentiert"
git push
```
## 30.11.2026: Einheit 1.8 Dienste und Autostart
- Get-Service zeigt 106 laufende Dienste
- Autostart (Task-Manager): jusched.exe (Java-Update), ChatGPT Desktop, Lively Wallpaper
## 1.12.2026: Abschlussaufgabe Stufe 1
Prozess gefunden (PID, Startzeit), Protokoll ausgelesen, SHA-256-Prüfsumme 
einer laufenden Datei gebildet und erklärt, was sie beweist. Stufe 1 bestanden.
## Do 3.12.2026: Einheit 2.1, VM haerten (Demo Stufe 1)
- Zweiten Nutzer 'wartung' angelegt (ohne sudo-Rechte)
- SSH-Schluessel-Anmeldung eingerichtet und getestet (ssh-copy-id)
- Passwort-Login in sshd_config deaktiviert (PasswordAuthentication no)
- Firewall (ufw) aktiviert, nur SSH erlaubt
## Do 3.12.2026: Einheit 2.2, Updates und Zeitsync (apt, chrony)
- apt update / apt upgrade kennengelernt (Paketverwaltung)
- Fehler gefunden: Systemuhr war seit 30.11. stehengeblieben
- Ursache gefunden ueber timedatectl, behoben durch Neustart von chrony
- 37 Pakete erfolgreich aktualisiert

## Fr 4.12.2026: Einheit 2.3, Nutzerverwaltung und Rechte
- groups, usermod -aG (append statt ueberschreiben) kennengelernt
- chmod in Zahlen verstanden: r=4 w=2 x=1, an echten ls -la Rechten geuebt (750, 600, 700, 644)
- chown erklaert: aendert Besitzer/Gruppe, nicht die Rechte
- SSH-Passphrase vertieft: Offline-Knacken (Datei noetig) vs Online-Bruteforce beim Passwort

## So 6.12.2026: Mac-Entwicklungsumgebung
- LM Studio 0.4.30 installiert, beschädigten Download nicht umgangen, sondern neu geladen (Integrität)
- Server abgesichert: nur localhost, CORS und MCPs aus, Auto-Unload nach 5 Minuten (Attack Surface, Least Privilege)
- Modellwahl nach RAM-Rechnung: Qwen3.6 27B, MLX, 4-bit, 16 GB
- Geprüft: Homebrew, Git, Python 3.15; neu: gh, Anmeldung per Browser (OAuth Device Flow, Token im Schlüsselbund)
- venv verstanden und getestet; Repo meine-projekte privat auf GitHub gebracht
- Rote Prüfung (Python 3.9 End of Life) analysiert, Patch geprüft und gepusht, Prüfung grün; lokal 107 passed, 8 skipped