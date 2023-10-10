# Environnement Jelastic
Les serveurs de productions pour la base de données, Vue et l'api sont hébergés sur Jelastic.

<img src="https://user-images.githubusercontent.com/94681693/235131007-d85998d0-4f06-42c5-9765-1ced2fd7413b.png"  width="400"></img>
## Postgres
1. Créer le nœud de base de donnée Postgres. Version : `PostgreSQL 15.2`
2. Renommer le nœud par "Cars"
3. Une config sera ajouté dans [NGINX](#nginx)pour l'accès sur un port différent de 5432

## API
1. Créer un nœud NodeJS en choisissant **NPM 16.19.1** comme manageur de packet.
2. Renommer le nœud par "API"
3. Modifier ou ajouter les variables d'environnement suivantes:

|nom de la variable|contenu|
|------------------|-------|
|DATABASE_URL|postgresql://`<utilisateur de la db>`:`<mot de passe de l'utilisateur db>`@`<adresse ip local de la db>`:5432/postgres?schema=cars|
|JELASTIC_EXPOSE|3000|
|PORT|3000|
|RACE_ADDING_AUTHORIZED_SECTION|["`<nom de la section autorisée à ajouter des courses>`"]|
|ROOT_DIR|/home/jelastic/ROOT/api|
|NODE_ENV|production|

4. Configurer l'auto déploiement avec GitHub.

## Configurer un auto déploiement avec GitHub
1. Depuis une des session de terminal ssh qui se trouve dans l'environnement, générer un couple de clé publique/privée.
2. Ajouter la clé public sur le répertoire GitHub, dans **Settings**, **Deploy keys**, **Add deploy key**, coller la clé publique, mettre un titre et ajouter la clé.
3. Sur Jelastic, dans **Paramètres**, **Clés SSH**, **Clé privées**, **Ajouter une clé privée**, mettre un nom et coller la clé privé, ensuite enregistrer la clée
4. Dans le **Gestionnaire de déploiement**, **Ajouter un répertoire**, configurer le répertoire comme ci-dessous

![image](https://user-images.githubusercontent.com/94681693/235142662-b9f33efc-e6fd-4ca2-8d0a-edecaeb2c15e.png)

5. Au niveau du déploiement du noeud sur lequel on veut déployer le répertoire, cliquer sur **Déployer à partir de Git / SVN** et configurer le comme ci-dessous :

![image](https://user-images.githubusercontent.com/94681693/235143632-7573e84c-e858-4327-b420-9a856cacdeb4.png)


## Vue
1. Créer un nœud NodeJS supplémentaire en choisissant **NPM 16.19.1** comme manageur de packet
2. Renommer le nœud par "View"
3. Modifier ou ajouter les variables d'environnement suivantes:

|nom de la variable|contenu|
|------------------|-------|
|JELASTIC_EXPOSE|8080|
|RACE_ADDING_AUTHORIZED_SECTION|["`<nom de la section autorisée à ajouter des courses>`"]|
|ROOT_DIR|/home/jelastic/ROOT/front|
|NODE_ENV|production|
|DOCKER_EXPOSED_PORT|21,22,25,443,7979,80,8080|
|VITE_DOMIAN_NAME|gp.divtec.ch|
|VITE_ROUTE_API|https://gp.divtec.ch/api/|
|VITE_URL_LIVE_YOUTUBE|`<url du live YouTube de la course>`|

4. Configurer l'auto déploiement avec GitHub. Comme dans l'exemple du dessus

## SSL
Pour le bon fonctionnement du site web, il est nécessaire d'activer les certificats SSL
1. Sur le tableau de bord se rendre dans MARKETPLACE
2. Dans la barre de recherche, rechercher **Let's Encrypt Free SSL** et le sélectionner
3. Ajouter "gp.divtec.ch" dans **External Domain(s)**
4. Sélectionner le nom de l'environement
5. Sélectionner le noeud sur lequel l'ajouter (Reverse proxy)

<img src="https://github.com/divtec-cejef/2023-CCH-PO-Circuit-et-API/assets/94681693/5323056a-f6a3-4887-87b2-97d092e6677d.png"  width="400"></img>

6. Cliquer **Install**

## NGINX
1. Ajouter un noeud **NGINX 1.24.0** en tant que LoadBalancer
2. Ajouter une adresse IPv4 publique au nœud 
3. Renommer le nœud par "Reverse proxy"
3. Afin de pouvoir y accéder par internet avec un domaine personnalisé, il est nécessaire d'ajouter une IP Publique au nœud NGINX
3. Dans le dossier `/etc/nginx/conf.d` créer un dossier `personalizedConfigs` et y créer un fichier `nginx-custom.conf`
4. Ajouter le code suivant pour configurer les accès à partir d'internet
```nginx
http {     
  
    server {
        listen       443 quic reuseport;
        listen       443 http2 ssl;
        listen       [::]:443 quic reuseport;
        listen       [::]:443 http2 ssl;
        server_name         gp.divtec.ch;
        ssl_certificate      /var/lib/jelastic/SSL/jelastic.chain;
        ssl_certificate_key  /var/lib/jelastic/SSL/jelastic.key;

        gzip on;
        gzip_types application/javascript text/css;
        gzip_min_length 1000;
        gzip_proxied no-cache no-store private expired auth;

        location / {
            proxy_pass http://10.100.15.243:8080;
        }

        location /api {
            rewrite ^/api/(.*) /$1 break;
            rewrite ^/api / break;
            proxy_pass http://10.100.5.29:3000/;
        }

        location /socket.io {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;

            proxy_pass http://10.100.5.29:3000;

            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
  
    server {
   	listen 80 default_server;
    	server_name _;

    	return 301 https://$host; 
    }
}

stream {
    server {
        listen 5432;

        proxy_connect_timeout 60s;
        proxy_socket_keepalive on;
        proxy_pass 10.100.2.133:5432;
    }
  
  	server {
        listen 3306;

        proxy_connect_timeout 60s;
        proxy_socket_keepalive on;
        proxy_pass 10.100.2.133:5432;
    }
}
```
4. Dans le fichier `/etc/nginx/nginx.conf` commenter la ligne `include /etc/nginx/nginx-jelastic.conf;` et ajouter la ligne `include /etc/nginx/conf.d/personalizedConfigs/nginx-custom.conf;`

