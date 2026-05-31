
<img width="100%" alt="image" src="https://github.com/user-attachments/assets/c07454fe-a76b-48ed-9a20-913f50c0ad0c" />

## Indleiding

### Wat is MongoDB?

MongoDB is een NoSQL database die gegevens opslaat in documenten in plaats van tabellen. Hierdoor is de database flexibel en geschikt voor toepassingen waarbij de structuur van de gegevens regelmatig kan veranderen.

---

### Voordelen van NoSQL database?

- Flexibiliteit door de afwezigheid van tabellen.
- Kan gemakkelijk meegroeien wanneer er meer gebruikers of data bijkomen.
- Werkt snel, ook wanneer er veel gegevens opgeslagen worden.
- Wordt vaak gebruikt voor moderne websites en webapplicaties.

---

### Toepassing in de Praktijk

MongoDB wordt vaak gebruikt voor webapplicaties, mobiele applicaties en cloudplatformen. Dankzij de flexibele datastructuur is het geschikt voor toepassingen waarbij veel gegevens verwerkt en opgeslagen moeten worden.

Enkele bedrijven die MongoDB gebruiken zijn:
 - **Retail & E-commerce:** Walmart (voor het beheer van de enorme productcatalogus) en eBay.
- **Financiële sector:** Goldman Sachs, Mastercard en Coinbase.
- **Technologie & Telecom:** Cisco, Verizon en Zendesk.
- **Logistiek & Transport:** Toyota.
- **Gezondheidszorg:** Novo Nordisk

---
## Installatie

Voor de installatie en gebruik van MongoDB via Docker. Ik heb voor deze installatie al een nieuwe directory gemaakt genaamd `mongodb` met daarin een leeg `docker-compose.yml` file voor later gebruik.

**Stap 1**
Checken op de versie van Docker en de versie van MongoDB vaststellen

```
docker --version
$MONGODB_VERSION = "8.0-ubi8"
```

Daarna de container opstarten met:

```
docker run --name mongodb -d -p 27017:27017 mongodb/mongodb-community-server:$MONGODB_VERSION

```
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5891a097-ecd9-49f3-8585-3d921c3ddfde" />

---
**Stap 2**

Met `docker ps` kan je checken of de container draait, dan moet je `up` zien staan.

Dan kan je een MongDB shell opstarten

```
docker exec -it mongodb mongosh
```

<img width="1000" src="https://github.com/user-attachments/assets/23c78838-bc59-4b7e-9f38-1911c02e5cb4" />

---

### Basis Commando's


Met `docker stop mongodb` kan je de container stop zetten. Met `docker start mongodb` kan je ze weer starten.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/358adc6c-3325-4490-9b24-7722156435d2" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/5ff83d36-c5d7-4caf-94f7-4e7ec45638d6" />

---
De mongodb logs tonen, dit is handig om te zien of de container opgestart is, connectie problemen opsporen, foutmeldingen bekijken.

```
docker logs mongodb
```
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/3b5102a1-715e-4fcb-ada4-0c19eb9af707" />

---

De container stoppen en verwijderen

```
docker stop mongodb
docker rm mongodb
```

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/1bffdc4a-dfe1-4d6d-89d6-4549422be57b" />

---

### Beheersoftware

Om wat extra's te kunnen doen met de mongodb container vullen we nu het `.yml` document met:

```
version: '3'

services:

  mongodb:
    image: mongo
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: admin123
    volumes:
      - ./data:/data/db

  mongo-express:
    image: mongo-express
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: admin123
      ME_CONFIG_MONGODB_URL: mongodb://admin:admin123@mongodb:27017/?authSource=admin
    depends_on:
      - mongodb
```
en starten we de container op met

```
docker compose up -d
```
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2b4ceeda-5d0f-4a0c-8db6-59492bd00d9a" />

---

Nadat de container opgestart is kan je nu surfen naar `http://localhost:8081`
Daar ga je moeten inloggen:
User: admin
Password : pass

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7d346d05-da7a-4f5f-a408-808313ab01c8" />
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/60f9ecb8-d0a1-4d4f-85f4-f84fe38603d1" />

---
In Mongo Express kan je dus een database maken met collecties, allemaal zonder een lijn SQL zelf te schrijven.

Hier heb ik een eigen database aangemaakt.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/cee2572e-788a-4f2c-b287-1eb76f9d9ec7" />

Een eigen collectie.
<img width="1896" height="1083" alt="image" src="https://github.com/user-attachments/assets/da063e10-48f5-4b98-b234-3fc3484a1977" />


In de collectie een document toevoegen.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/1ca13ee8-e2b0-41a2-8297-494ed9f6300f" />
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5c138b47-14ba-4b56-8d93-461fd0261008" />

---

### Beheer

**Back-ups**
Een eenvoudige manier om een backup te maken is de folder kopiëren of exporteren via Docker.

```
docker cp mongodb:/data/db ./backup
```

Dit kopieert de database data naar je lokale map.

---

**Docker Volumes**

MongoDB bewaart z'n data standaard binnenin de container. Een container is van nature tijdelijk, verwijder je hem, dan is alle data ook weg.

De oplossing: een volume of bind mount
Je koppelt een map op jouw eigen pc aan een map binnenin de container. Zo wordt de data buiten de container opgeslagen, op jouw harde schijf.
In je `docker-compose.yaml` ziet dat er zo uit:

```
yamlvolumes:
  - ./data:/data/db
```
Dit zegt eigenlijk:

> Sla alles wat MongoDB opslaat in /data/db op in de map ./data op mijn eigen pc.

Werken met volume zorgt er eigenlijk voor dat de data altijd beschikbaar is en veilig staat op jouw schijf zelf.


