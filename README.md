# Instal·lació i preparació Duplicati

### Amb la màquina virtual apagada, afegim un segon disc de 10 GB.

### Engega la màquina virtual i inicia sessió a Windows 11. A l'administrador de discos, inicialitza i formata el nou disc com a NTFS.

![alt text](image.png)

![alt text](image-1.png)

### Descarrega: Ves a la web oficial de Duplicati i baixa l'instal·lador per a Windows (.msi).

![alt text](image-2.png)

He anat a la web oficial de Duplicati (duplicati.com/download) i he baixat l'instal·lador per a Windows (.msi).

### Instal·la: Executa l'arxiu i segueix l'assistent. Assegura't de marcar l'opció per executar-lo a l'inici (Launch Duplicati at startup).

![alt text](image-3.png)

He executat l'arxiu .msi i he seguit l'assistent fins al final. He comprovat al Gestor de tasques que Duplicati s'executa a l'inici de Windows.

### Obre la interfície: Duplicati funciona a través del navegador web. Un cop instal·lat, s'obrirà automàticament a http://localhost:8200.

![alt text](image-4.png)

Duplicati funciona des del navegador. L'he obert a http://localhost:8200 i he triat fer-lo servir en local, sense connectar-lo a la consola.

# Configuració de la còpia local (unitat externa)

### Fes clic a "Afegir còpia de seguretat" > "Configurar una nova còpia de seguretat".

![alt text](image-5.png)

### Pas 1: General:

### Nom: Còpia Local - C Users
### Xifratge: Deixa AES-256.
### Contrasenya: Genera una contrasenya forta.

![alt text](image-13.png)

![alt text](image-14.png)

He creat una còpia de seguretat nova, li he posat un nom i una contrasenya per xifrar les dades.

### Pas 2: Destí

### Tipus d'emmagatzematge: Unitat o carpeta local.
### Ruta de la carpeta: Navega i selecciona el segon disc que has afegit (per ### exemple, D:\Backups\DuplicatiLocal).

![alt text](image-8.png)

![alt text](image-5.png)

He triat "File system" (unitat o carpeta local) i he posat la ruta H:\Backups\DuplicatiLocal, que és el segon disc. He fet una prova per comprovar que funciona.

### Pas 3: Dades d'origen

### Navega per l'arbre de carpetes i marca la casella de: C:\Users.
### Recomanació: Dins de "Filtres" o "Excloure", és bona idea afegir una regla per excloure arxius temporals (com la carpeta AppData\Local\Temp o les memòries cau dels navegadors), ja que ocupen molt espai i canvien constantment.

![alt text](image-6.png)

![alt text](image-7.png)

He marcat la carpeta C:\Users per fer la còpia de tots els usuaris. He afegit un filtre per excloure la carpeta AppData\Local\Temp, perquè té arxius temporals que ocupen espai i no serveixen.

Pas 4: Horari

### Marca "Executar còpies de seguretat automàtiques".
### Pròxima vegada: Fixar l'hora desitjada.
### Repetir cada: indica la periodicitat que desitgis.
### Dies permesos: Marca tots els dies si es vol fer la còpia cada dia.

![alt text](image-10.png)

![alt text](image-9.png)

He programat la còpia perquè es faci automàticament cada dia a les 14:00, tots els dies de la setmana.

### Pas 5: Opcions
### Mida del volum: 50MB (per defecte està bé).
### Retenció de còpies: Selecciona "Retenció intel·ligent de còpies de seguretat" (guarda una cada hora les últimes 24h, una diària la setmana següent, etc., per estalviar espai).

![alt text](image-12.png)

He deixat la mida del volum a 50 MB i he triat la "Retenció de còpies intel·ligent", que esborra les còpies antigues automàticament per estalviar espai.