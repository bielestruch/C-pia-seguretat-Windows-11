# Instal·lació i preparació Duplicati

Amb la màquina virtual apagada, afegim un segon disc de 10 GB.

Engega la màquina virtual i inicia sessió a Windows 11. A l'administrador de discos, inicialitza i formata el nou disc com a NTFS.

![alt text](image.png)

![alt text](image-1.png)

Descarrega: Ves a la web oficial de Duplicati i baixa l'instal·lador per a Windows (.msi).

![alt text](image-2.png)

Instal·la: Executa l'arxiu i segueix l'assistent. Assegura't de marcar l'opció per executar-lo a l'inici (Launch Duplicati at startup).

![alt text](image-3.png)

Obre la interfície: Duplicati funciona a través del navegador web. Un cop instal·lat, s'obrirà automàticament a http://localhost:8200.

![alt text](image-4.png)

# Configuració de la còpia local (unitat externa)

Fes clic a "Afegir còpia de seguretat" > "Configurar una nova còpia de seguretat".

![alt text](image-5.png)

Pas 1: General:

Nom: Còpia Local - C Users
Xifratge: Deixa AES-256.
Contrasenya: Genera una contrasenya forta.

![alt text](image-6.png)

![alt text](image-7.png)

Pas 2: Destí

Tipus d'emmagatzematge: Unitat o carpeta local.
Ruta de la carpeta: Navega i selecciona el segon disc que has afegit (per exemple, D:\Backups\DuplicatiLocal).

![alt text](image-8.png)

![alt text](image-5.png)

Pas 3: Dades d'origen

Navega per l'arbre de carpetes i marca la casella de: C:\Users.
Recomanació: Dins de "Filtres" o "Excloure", és bona idea afegir una regla per excloure arxius temporals (com la carpeta AppData\Local\Temp o les memòries cau dels navegadors), ja que ocupen molt espai i canvien constantment.

![alt text](image-6.png)

![alt text](image-7.png)