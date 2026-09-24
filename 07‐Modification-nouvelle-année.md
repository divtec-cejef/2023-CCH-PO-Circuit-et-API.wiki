# Étapes pour mettre à jour le projet pour une nouvelle années

## 1. statistiques
voir la page `08-Statistique` se trouvant sur le wiki
## 2. étiquette
voir la page `09-Etiquette` se trouvant sur le wiki

## 3. maj base de donnée
voir la page `09-Etiquette` sous le sous titre `Mettre les données dans la base de donnée` se trouvant sur le wiki

## 4. mettre à jour sponsor
1) Cloner ce projet en local avec WebStorm
2) Ensuite il faut modifie du code dans plusieurs fichiers (SponsorsView.vue, UserView.vue, HistoryView.vue). Ces fichiers se trouvant dans [front/src/views/]
3) dans ses fichiers se trouvent des tableaux, ainsi que les images des sponsors :
```
// importation des images 
import badgeGlobaz from '@/assets/img/globaz.png';
import badgeDecovi from '@/assets/img/decovi.png';
import badgeBusch from '@/assets/img/Busch.png';
import badgeLouisLang from '@/assets/img/Louis lang.png';
import badgeWillemin from '@/assets/img/badgeWillemin-macodel.png';

// tableau des sponsors
const sponsors = [
  { name: 'Globaz', image: badgeGlobaz },
  { name: 'Décovi', image: badgeDecovi },
  { name: 'Atelier Busch', image: badgeBusch },
  { name: 'Louis-lang', image: badgeLouisLang },
  { name: 'Willemin-Macodel', image: badgeWillemin },
];
```
4) Pour ajouter un sponsor, il suffit d'ajout son image dans [front/src/assets/img], puis de l'importer (comme dans l'exemple ci-dessus). Ensuite, il faut ajouter une nouvelle colonne dans le tableau, avec le nom et l'image du sponsor

5) Allez voir la page manipulations des projets pour accéder au site en localhost
6) Allez sur /admin/sponsors?query_id=1111 sur le site en localhost