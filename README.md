# Mes heures

Site personnel d'encodage des heures de prestation, aux couleurs de la commune de Saint-Gilles (repris de l'onglet « Mes heures » du site SVH).

- Pointages : travail (début, fin, pause), congé, maladie, jour férié, récupération
- Horaire par jour dans le profil (début, fin, pause) : heures dues calculées et pointage prérempli selon le jour
- Totaux par semaine et par mois, heures supplémentaires, solde de l'année
- Congés comptés en heures (journée complète ou partielle), avec le solde restant en heures et son équivalent en jours
- Heures compensatoires : pot alimenté par les heures supp., à prendre par journée complète ou par heures (ex. 2h), ajouts et retraits manuels avec historique
- Jours fériés belges automatiques à partir de 2027, avec jours de remplacement
- Relevé mensuel à imprimer ou enregistrer en PDF, et export Excel du mois
- Sauvegarde / restauration JSON (accepte aussi une sauvegarde de l'ancien site SVH : seules les heures et le profil sont repris)

## Mise en route

1. Créer un projet sur https://console.firebase.google.com (ex. `mes-heures`).
2. Activer **Authentication → E-mail/Mot de passe** et **Firestore Database**.
3. Dans les règles Firestore, n'autoriser chaque utilisateur qu'à ses propres données :

   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == uid;
       }
     }
   }
   ```
4. Application Web « Mes heures » déjà ajoutée : sa configuration est dans `index.html` (projet `mes-heures-d2ea9`).
5. Publier avec GitHub Pages (Settings → Pages → branche `main`, dossier `/`).
