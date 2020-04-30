I skal bruge en SSH-klient, en SFTP-klient, og en texteditor.

## Fælles
- Hostname: uni.oqaasileriffik.gl
- Port: 22 eller 443. Port 22 er den normale port, men desværre blokerer Ilisimatusarfik for port 22, så serveren tillader også port 443.
- Vær opmærksom på at når man skriver passwords i terminaler, så kommer der ikke noget på skærmen. Du kan altså slet ikke se at du skriver. Dette er med vilje og helt normalt.

### Windows
- SSH-klient: Installer PuTTy fra https://www.putty.org/ - filen `putty-64bit-0.73-installer.msi` er nyeste version.
  - Benyt PuTTy til at forbinde til `Host Name (or IP address)` uni.oqaasileriffik.gl, med `Port` 443, og med `Connection type` SSH.
  - Dette åbner en forbindelse til Canada og en terminal hvori det meste af arbejdet foregår.
- SFTP-klient og texteditor: Installer Notepad++ fra https://notepad-plus-plus.org/ - filen `npp.7.8.6.Installer.x64.exe` er nyeste version.
  - Start Notepad++ og installer og konfigurer plug-in NppFTP
  - Det ser ca. sådan her ud:
    - https://uni.oqaasileriffik.gl/windows-nppftp-01.png
    - https://uni.oqaasileriffik.gl/windows-nppftp-02.png
    - https://uni.oqaasileriffik.gl/windows-nppftp-03.png
    - https://uni.oqaasileriffik.gl/windows-nppftp-04.png
    - https://uni.oqaasileriffik.gl/windows-nppftp-05.png
    - https://uni.oqaasileriffik.gl/windows-nppftp-06.png

### macOS
- SSH-klient: macOS har indbygget SSH-klient. Fra Hjælpeprogrammer, åbn Terminal. Herfra kan man skrive `ssh -p 443 -l BRUGERNAVN uni.oqaasileriffik.gl` for at forbinde til serverens terminal.
- Texteditor: Installer http://subethaedit.net/
- SFTP-klient: Installer https://cyberduck.io/
  - Konfigurer Cyberduck til at forbinde til SFTP server uni.oqaasileriffik.gl på port 443