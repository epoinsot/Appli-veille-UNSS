# Appli veille Opuss – Versailles

## Objectif
Prévenir les animateurs d'AS par notification push quand un article Opuss
les concernant paraît ou est corrigé.

## Décisions prises
- Notifications push uniquement (pas d'e-mail, pas de WhatsApp)
- Version pilote : département 78
- L'appli garde seulement titre, date, activité, lien (jamais de noms d'élèves)
- Historique des notifications : liste commune (titre, date, activité, lien), filtrée par rubriques ; marquage « lu » enregistré sur le téléphone seulement
  
## Règles techniques
- Nouvel article = numéro inconnu ; correctif = date modifiée
- Ne pas interroger Opuss avant l'accord écrit de l'UNSS

## En attente (réponses DSI)
- Autorisation écrite, double authentification, fréquence, RGPD
- Authentification : durée de session, « rester connecté », redirection vers l'article après connexion

## Prochaine étape
Prototype avec données fictives
