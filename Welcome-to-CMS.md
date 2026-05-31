<img width="100%" alt="image" src="https://github.com/user-attachments/assets/2bc137d3-93e9-4c5b-ad66-187008a19ae3" />

## Inleiding

### Welke CMS en waarom?

WordPress is een Content Management System (CMS) waarmee je websites kan bouwen zonder veel te coderen. Het wordt vaak gebruikt voor blogs, portfolio’s en bedrijfswebsites.

Ik heb gekozen voor WordPress omdat het een van de eenvoudigste CMS-systemen is en snel kan worden opgezet met Docker.
In vergelijking met Drupal en Joomla is WordPress gebruiksvriendelijker en kan je snel een website bouwen met behulp van themes en plugins.

---

### Belangrijke concepten van Wordpress

**Themes**

Themes bepalen het design van de website. Ze zorgen voor de layout, kleuren en structuur van de site zonder dat je code moet schrijven.

bijoorbeeld: Astra, OceanWP

---

**Plugins**

Plugins zijn uitbreidingen die extra functies toevoegen aan WordPress, zoals contactformulieren, SEO-tools of page builders.

bijoorbeeld: Elementor,Contact Form 7

---

**Pages vs Posts**

Pages: statische inhoud
Posts: dynamische content

---


## Opstart-instructies

**Stap 1**

In docker desktop pull je de wordpress docker image van docker hubmet het volgende commando.

```
docker pull wordpress
```

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e574c8a0-ee0f-46fd-a6e3-cf399998c8fc" />

---
**Stap 2**

Nu maken we een nieuwe directory aan en een mapje erin "wordpress", daar maken we de `.yml` file in.

```
mkdir wordpress
```

```
cd wordpress
```

```
notepad docker-compose.yml
```

in dit `.yml` file plakken we het volgende

```
services:
  db:
    # We use a mariadb image which supports both amd64 & arm64 architecture
    image: mariadb:10.6.4-focal
    # If you really want to use MySQL, uncomment the following line
    #image: mysql:8.0.27
    command: '--default-authentication-plugin=mysql_native_password'
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=somewordpress
      - MYSQL_DATABASE=wordpress
      - MYSQL_USER=wordpress
      - MYSQL_PASSWORD=wordpress
    expose:
      - 3306
      - 33060
  wordpress:
    image: wordpress:latest
    volumes:
      - wp_data:/var/www/html
    ports:
      - 80:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wordpress
      - WORDPRESS_DB_PASSWORD=wordpress
      - WORDPRESS_DB_NAME=wordpress
volumes:
  db_data:
  wp_data:
```

Nu starten we de container op.

```
docker compose up -d
```

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/638cafdf-c659-4f2a-b769-246dd41ae17e" />

---

Bij problemen van het opstarten of aanmaken van de files, kan je surfen naar `https://github.com/docker/awesome-compose/tree/master/official-documentation-samples/wordpress/`. Hier staat alles in detail uitgelegd wat je kan doen.

---

**Stap 3**

Om naar wordpress te gaan ga je in een browser naar keuze en surf je naar `http://localhost:80`.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/f84604bc-8235-4be2-9d9d-ae8fa05eb2ca" />

---
**Stap 4**

Op de volgende pagina vul je de nodige gegevens in.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a2582805-2005-4315-a8ed-ec6d5c56a0cb" />

---
**Stap 5**

Even inloggen.

<img width="500" alt="image" src="https://github.com/user-attachments/assets/c8965271-7efb-46e7-9f30-0af84397c1e9" />

---
**Stap 6**

Dan naar het tablad pages gaan om de gewenste pagina's toe te voegen.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/a30e7a97-d9e6-44cf-89da-1e9e1d6a1fe0" />
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0462b8a2-01f4-4d89-8694-7bbbf1fb48ee" />

---
**Stap 7**

Bij **Appearance** heb je de mogelijkheid om de gewenste paginas aan de menu toe te voegen.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/f3290707-e02a-40ec-abfe-d0c2a624e20a" />

---
**Stap 8**

Als je hebt gemaakt wat je wilde maken, dan klik je op **Publish**, dan in de linker-boven hoek op localhost om naar je website te gaan

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/8106cd35-a0bf-4131-a231-e41d38dfb6a6" />

