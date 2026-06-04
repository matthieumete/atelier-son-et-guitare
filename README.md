# Ateliers Son et Guitare — Site web

Site vitrine de l'association **Ateliers Son et Guitare** (loi 1901), à Saint-Orens de Gameville (31650) : cours de guitare blues/rock, MAO, enregistrement, mixage et production musicale.

## Structure

| Page | Fichier |
|------|---------|
| Accueil | `index.html` |
| Qui sommes-nous | `qui-sommes-nous.html` |
| Prestations | `prestations.html` |
| Tarifs | `tarifs.html` |
| Contact | `contact.html` |

```
assets/
  css/style.css   D.A. (noir charbon + orange ambré + crème, motif d'onde sonore)
  js/main.js      menu mobile, animations au scroll, formulaire mailto
  img/            logo détouré + photos studio, portraits, Château Catala
```

## Lancer en local

Site 100 % statique, aucune dépendance. Ouvrir `index.html` dans un navigateur, ou servir le dossier :

```bash
python -m http.server 8000
# puis http://localhost:8000
```

## Notes

- Le **logo** a été détouré (fond transparent) pour s'intégrer à la direction artistique sombre.
- Le **formulaire de contact** ouvre le client mail de l'utilisateur (`mailto:sonetguitare@gmail.com`). Pour un envoi sans client mail, brancher un service type Formspree/Netlify Forms.
- Liens **Facebook / Instagram** : marqués « à venir » (à activer dès création des comptes).
- Polices : Google Fonts (Oswald + Inter).

## Crédits

Photos : studio & portraits Ateliers Son et Guitare. Réalisation : site statique HTML/CSS/JS.
