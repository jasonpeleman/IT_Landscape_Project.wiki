
<img width="100%" alt="docker-banner" src="https://github.com/user-attachments/assets/1fbbf164-e504-4087-9ae1-385191474ed2" />

## Inleiding

### Wat is Docker?

Docker is een platform waarmee je applicaties kan uitvoeren in containers. Een container bevat alles wat een applicatie nodig heeft om te draaien, zoals code en configuratie.

Hierdoor kan een applicatie overal hetzelfde werken en is het probleem opgelost,
> "Bij mij werkt het wel en ik weet niet waarom niet bij jou".

---

### Waarom wordt Docker gebruikt?

Docker wordt gebruikt om ervoor te zorgen dat applicaties overal op dezelfde manier werken. 
Dit voorkomt problemen waarbij een applicatie op de ene computer wel werkt, maar op een andere niet. 
Met Docker krijgt iedereen dezelfde containers en configuratie, waardoor samenwerking eenvoudiger en consistenter wordt.

---

### Historische context

Docker werd gelanceerd in 2013 door Docker Inc.

Voor Docker werden vooral Virtual Machines gebruikt om applicaties te draaien en te isoleren. Dit werkte goed, maar was zwaar omdat elke `Virtual Machine` een volledig besturingssysteem nodig had.

Hierdoor duurde het opstarten langer en gebruikte het veel meer resources zoals CPU en geheugen.

Docker heeft dit probleem opgelost door gebruik te maken van containers. Containers zijn veel lichter omdat ze het besturingssysteem van de host delen in plaats van een volledig eigen besturingssysteem te gebruiken.

Hierdoor starten containers sneller op en gebruiken ze minder systeembronnen, maar blijven ze toch gescheiden van elkaar.

Een bijkomend voordeel is dat als een container niet goed werkt of defect is, deze meestal gewoon verwijderd en opnieuw aangemaakt kan worden zonder problemen. Dit maakt het werken met Docker flexibel en efficiënt.

---

### Huidige toepassingen van Docker

Docker wordt vandaag veel gebruikt in de softwarewereld en in cloudomgevingen.

Het wordt vooral gebruikt om applicaties snel en betrouwbaar te ontwikkelen, testen en uit te rollen.

---
## Installatie

**Stap 1**
Om met Docker te kunnen werken, moet je eerst Docker Desktop installeren op je computer. Dit programma zorgt ervoor dat je containers kan maken, beheren en uitvoeren. In de volgende stappen wordt uitgelegd hoe je Docker installeert.

Om te beginnen ga je naar de officiële website van Docker om het installatiebestand te downloaden:

> https://www.docker.com/products/docker-desktop/

<img width="1000" alt="step1" src="https://github.com/user-attachments/assets/36c147a4-0ef9-46d8-9a1d-23e2a5bc1219" />

---
**Stap 2**
Als de download klaar is, open je het `.exe` bestand.

Je hoeft niets aan te passen, je kan gewoon op **OK** klikken.

<img width="1000" alt="step2" src="https://github.com/user-attachments/assets/d5c3dd09-6ca8-4fe2-aeed-90da14c69bcc" />

---
**Stap 3**
Na de installatie heeft het programma een herstart nodig. Je kan dit meteen doen of later, maar uiteindelijk moet je computer herstart worden.

<img width="1000" alt="step3" src="https://github.com/user-attachments/assets/dbea6ddf-e0fd-4309-998b-7f54427168b2" />

---
**Stap 4**
Wanneer de computer opnieuw is opgestart, opent Docker Desktop automatisch. Er verschijnt ook een terminal waarin gevraagd wordt om Linux (WSL) te installeren.

Je moet hier gewoon een toets indrukken en daarna op **Accept** klikken in Docker.

<img width="1000" alt="step4" src="https://github.com/user-attachments/assets/4cdec4e1-3b95-4184-a6cc-cb281f581704" />

---
**Stap 5**
Wanneer Linux correct is geïnstalleerd, mag je de terminal sluiten. In Docker Desktop hoef je niet verplicht in te loggen, je kan dit overslaan.

<img width="1000" alt="step5" src="https://github.com/user-attachments/assets/1d9eefd8-ad87-411e-a61e-d00a5ba2b5c6" />

---
**Stap 6**
Bij het openen kan het zijn dat je een melding krijgt. Je kan rechtsonder op het icoontje `>_` klikken om een terminal te openen en het volgende commando uitvoeren:

```
wsl --update
```
<img width="1000" alt="step6" src="https://github.com/user-attachments/assets/8ecc347b-6397-4693-a5bb-dfffb85f7b9f" />

---
**Stap 7**
Als er staat dat alles al geïnstalleerd is, kan je gewoon op Try Again klikken.

<img width="1000" alt="step7" src="https://github.com/user-attachments/assets/a5a15eba-cc13-4be4-a599-4e821125bd53" />

---
**Stap 8**
🎉 Klaar!
Proficiat, Docker Desktop is nu geïnstalleerd en klaar om te gebruiken.
<img width="1000" alt="step8" src="https://github.com/user-attachments/assets/5b901dba-c8f7-4f9e-b901-7fa1a6eb9dce" />


---

## Basis-Commando's

Hier zien we een aantal basiscommando’s die je kan gebruiken om Docker te gebruiken. Je kan deze uitvoeren in de terminal binnen Docker of in PowerShell (als administrator).

---

Om de huidige versie van Docker te controleren, gebruik je:

```
docker --version
```

`docker` start het Docker programma.
`--version` vraagt de geïnstalleerde versie op.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fd42d542-7b15-43db-bba6-2ecddd1a4a13" />

---

Om verder te werken met Docker maken we gebruik van een commando om een Docker image van Docker Hub te downloaden naar onze computer:

```
docker pull ubuntu
```

`pull` download een image van Docker Hub.
`ubuntu` naam van de image.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/facab4b1-2a27-41b3-81d9-698d329ba28e" />

---

Met dit commando start je een Ubuntu container:

```
docker run -it ubuntu
```

`run` start een container.
`-it` interactive terminal.
`ubuntu` image die gebruikt wordt.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/eaae9ad7-2c15-4945-ab19-160484d207b8" />

---

Actieve en vorige containers bekijken

```
docker ps -a
```

`ps` toont containers.
`-a` toont de actieve + gestopte containers.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c9a9d18f-ed0e-43e8-a2b2-6e6c2f26bdd1" />

---

### Ubuntu Commando's
### Wanneer je in de Ubuntu container zit, kan je deze Linux-commando’s gebruiken:
Bestanden bekijken die in de container zitten.
```
ls
```

`ls` lijst van mappen en bestanden.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/de3681f5-1764-49e1-ad98-806e97a703e1" />

---

Tekstbestand aanmaken met de tekst "Hallo Docker" in.
```
echo "Hallo Docker" > test.txt
```

`echo` print tekst.
`" "` de tekst die geschreven wordt.
`>` stuurt output naar een bestand.
`test.txt` naam van het bestand.

---

Weergeven wat er in het test.txt bestand zit
```
cat test.txt
```

`cat` toont inhoud van een bestand.
`test.txt` bestand dat gelezen wordt.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2b978196-4357-402c-b70f-bd2bdcf4d3a2" />

---

## Dockerfile

Een Dockerfile is een tekstbestand waarin beschreven wordt hoe een Docker image opgebouwd moet worden. Docker voert de instructies in het bestand stap voor stap uit om een image aan te maken.

---

Voorbeeld Dockerfile

```
FROM ubuntu:20.04 
RUN apt-get update && apt-get install -y curl && apt-get clean 
CMD ["bash"]
```

**Uitleg**

Elke Dockerfile begint met FROM, dus zegt welke basis image gebruikt wordt
`ubuntu:20.04` gebruikt Ubuntu versie 20.04.

---

RUN is de instructie die gegeven wordt bij het aanmaken van een image.

`apt-get update` werkt de pakketlijsten bij.

`apt-get install -y curl` installeert het programma curl.

`apt-get clean` verwijdert tijdelijke bestanden om de image kleiner te maken.

---

CMD zegt wat er moet gebeuren nadat de image gemaakt is.

`bash` opent een Linux terminal.

---

## Docker Compose

Docker Compose is een tool waarmee je meerdere containers tegelijk kan beheren met één bestand.

In plaats van meerdere `docker run` commando’s te gebruiken, beschrijf je alles in een YAML-bestand.

Daarna kan je met één commando alles starten of stoppen.

---

Voorbeeld Docker compose

```
services:
  ubuntu:
    image: ubuntu
    container_name: ubuntu-container
    tty: true
    stdin_open: true
```

`image: ubuntu` gebruikt de officiële Ubuntu image

`container_name` geeft de container een naam

`tty: true` zorgt ervoor dat je een terminal krijgt

`stdin_open: true` laat toe om input te geven (interactief)


Ubuntu wordt in Compose alleen gebruikt als test omgeving

**Container starten**

```
docker compose up
```

---

**Container stoppen**

```
docker compose down
```

---

**Als je interactief wil werken:**

```
docker exec -it ubuntu-container bash
```
