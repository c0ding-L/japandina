# Japandina — Project Overview & Build Plan

> **Statut :** Document produit et technique — version 1.0  
> **Produit :** Boutique familiale curatée + outil interne de vente sociale  
> **Marché initial :** Dakar + banlieue, Sénégal  
> **Plateforme :** Web mobile-first + WhatsApp + TikTok  
> **Langues :** Français + Anglais  
> **Devise :** FCFA

## 1. Vision produit

Japandina est une boutique en ligne familiale mobile-first qui permet à un fondateur et à des vendeuses familiales de vendre des produits variés avec une identité de marque commune.

Chaque produit est associé à une vendeuse identifiable. Le client peut découvrir un produit via TikTok ou WhatsApp, consulter une fiche produit claire, voir les avis, commander via WhatsApp ou payer directement, puis être livré à Dakar ou en banlieue.

La V1 privilégie la simplicité, la vitesse, la confiance et la conversion, plutôt qu’une marketplace complète.

## 2. Principes produit

- Mobile-first : Android, iPhone et desktop.
- Rapide sur réseau mobile faible.
- WhatsApp-first pour la relation et la conversion.
- TikTok-first pour la découverte.
- Une marque commune, avec vendeuse identifiable.
- Aucune commission au démarrage.
- Chaque vendeuse responsable de son produit.
- Avis et notes publics dès la V1.
- Statistiques de vente internes.
- Livraison à Dakar et banlieue sous 48 heures.
- Paiement à la livraison supporté.
- Pas d’application mobile native à la V1.
- Pas de multi-devises à la V1.

## 3. Personas

### Acheteuse

- Découvre un produit sur TikTok ou WhatsApp.
- Veut voir le prix, les photos, la disponibilité et les avis.
- Veut commander facilement.
- Peut préférer WhatsApp, Wave, Orange Money, carte bancaire ou COD.
- Veut une livraison claire et rapide.

### Vendeuse familiale

- Veut vendre ses produits sans complexité technique.
- Veut être visible dans une marque commune.
- Veut gérer son stock et voir ses commandes.
- Veut pouvoir modifier son prix avec validation.
- Ne veut pas payer de commission au début.

### Fondateur / admin

- Gère la marque, le catalogue global et les validations.
- Vend ses propres produits électroniques.
- Suit les ventes, les clics WhatsApp et les performances.
- Décide des évolutions produit et des règles de qualité.

## 4. Périmètre V1.0

### Inclus

- Catalogue produits.
- Fiche produit.
- Variantes : taille, couleur, modèle, poids, personnalisation.
- Images produits.
- Stock et disponibilité.
- Avis et notes publics.
- Lien produit partageable.
- Bouton WhatsApp prérempli.
- Panier simple.
- Commande.
- Paiement Wave.
- Paiement Orange Money.
- Paiement carte bancaire via Stripe.
- Virement.
- Paiement à la livraison.
- Livraison Dakar + banlieue.
- Frais de livraison par zone.
- Livraison offerte à partir d’un montant.
- Compte vendeuse avec mot de passe.
- Création de produit par vendeuse avec validation.
- Modification de prix et stock avec validation.
- Tableau de bord vendeuse.
- Back-office admin.
- Notifications WhatsApp, SMS et email.
- Suivi de la source de commande.
- Statistiques internes.
- Recherche.
- Multi-catégories.
- Multi-langue FR / EN.

### Exclus de la V1.0

- Application mobile native.
- Multi-devises.
- Marketplace multi-vendeurs complète.
- Reversement automatique.
- Messagerie intégrée.
- Système de litiges complexe.
- Programme de fidélité.
- Publicité interne.
- Recommandations IA.
- Abonnements.
- Multi-boutiques.

## 5. Périmètre V1.1

- Intégration Yango pour la livraison.
- Amélioration du tunnel de paiement mobile money.
- Automatisation partielle des reversements.
- Statistiques avancées.
- Amélioration des contenus TikTok.
- Optimisation SEO.
- Programme de contribution volontaire.

## 6. Périmètre V2

- Marketplace multi-vendeurs complète.
- Comptes vendeurs connectés.
- Reversements automatiques.
- Système de litiges.
- Publicité interne.
- Programme de fidélité.
- Recommandations IA.
- Application mobile native éventuelle.

## 7. Parcours utilisateurs

### Parcours 1 — Découverte TikTok

```text
TikTok
→ Lien fiche produit
→ Fiche produit Japandina
→ Avis, prix, stock, vendeuse
→ Bouton WhatsApp
→ Message prérempli
→ Confirmation vendeuse
→ Livraison
→ Avis
```

### Parcours 2 — Achat direct

```text
Site / TikTok
→ Catalogue
→ Fiche produit
→ Ajout au panier
→ Checkout
→ Choix livraison
→ Paiement Wave / Orange Money / carte / virement / COD
→ Confirmation
→ Livraison
→ Avis
```

### Parcours 3 — Vendeuse

```text
Connexion vendeuse
→ Création produit
→ Ajout photos, prix, stock, variantes
→ Soumission
→ Validation admin
→ Publication
→ Suivi commandes
→ Mise à jour stock
→ Statistiques
```

### Parcours 4 — Admin

```text
Connexion admin
→ Validation produits
→ Suivi commandes
→ Suivi vendeuses
→ Gestion catégories
→ Gestion zones de livraison
→ Statistiques globales
```

## 8. Architecture fonctionnelle

### Modules

- Catalogue.
- Produits.
- Variantes.
- Stock.
- Avis.
- Panier.
- Commandes.
- Paiements.
- Livraison.
- Vendeuses.
- Admin.
- Notifications.
- Statistiques.
- Internationalisation.

### Rôles

| Rôle | Permissions |
|---|---|
| Visiteur | Consulter, rechercher, ajouter au panier, commander |
| Client | Commander, suivre commande, laisser un avis |
| Vendeuse | Créer produit, soumettre, voir ses commandes, modifier avec validation |
| Admin | Valider, publier, gérer catalogue, commandes, vendeuses, zones, statistiques |

## 9. Modèle de données initial

### Entités principales

- User
- Seller
- Product
- ProductVariant
- ProductImage
- Category
- Inventory
- Review
- Cart
- CartItem
- Order
- OrderItem
- Payment
- DeliveryZone
- DeliveryFee
- Shipment
- Notification
- AnalyticsEvent

### Relations clés

- Un produit appartient à une vendeuse.
- Un produit peut avoir plusieurs variantes.
- Une variante peut avoir un stock propre.
- Une commande contient plusieurs articles.
- Une commande peut contenir des produits de plusieurs vendeuses.
- Un avis est lié à un produit et à un client.
- Une livraison est liée à une commande et à une zone.

## 10. Règles métier

- Un produit doit avoir au moins une image.
- Un produit doit avoir un prix en FCFA.
- Un produit doit être associé à une vendeuse.
- Un produit ne peut être publié sans validation admin.
- Une variante peut être indisponible.
- Une commande peut contenir plusieurs produits de plusieurs vendeuses.
- Une commande doit avoir un statut explicite.
- Un avis ne peut être laissé qu’après achat ou interaction vérifiable.
- Une modification de prix ou de stock par une vendeuse doit être validée.
- Un produit épuisé doit être visible comme indisponible.

## 11. Paiements

### V1.0

- Wave.
- Orange Money.
- Carte bancaire via Stripe.
- Virement.
- Paiement à la livraison.

### Architecture recommandée

- Les produits du fondateur sont encaissés directement.
- Les produits des vendeuses peuvent être encaissés par la plateforme selon le canal.
- Le reversement aux vendeuses est manuel au début.
- La traçabilité des reversements est obligatoire.
- L’automatisation des reversements est une évolution V1.1 ou V2.

### Risque

Le paiement centralisé pour les vendeuses transforme la plateforme en caisse centrale. Cela nécessite une gouvernance stricte des fonds, des litiges et des obligations réglementaires.

## 12. Livraison

### Zones

- Dakar.
- Banlieue.

### Frais

- Dakar : 1 500 à 2 000 FCFA.
- Banlieue : variable selon zone.

### Délai

- 48 heures maximum.

### Livraison offerte

- À partir d’un montant à définir.

### Yango

L’intégration Yango est prévue comme différenciateur, avec un prix de livraison plus calibré.

Elle sera traitée en V1.1 après validation du tunnel de commande.

## 13. Notifications

- WhatsApp.
- SMS.
- Email.

### Événements notifiés

- Création de commande.
- Confirmation de commande.
- Paiement reçu.
- Préparation.
- Expédition.
- Livraison.
- Retour.
- Avis laissé.

## 14. Avis et notes

- Notes de 1 à 5.
- Avis texte optionnel.
- Affichage sur la carte produit.
- Affichage sur la fiche produit.
- Modération possible.
- Statistiques internes.

## 15. Internationalisation

- Français par défaut.
- Anglais disponible.
- Devise unique : FCFA.
- Pas de multi-devises à la V1.

## 16. Exigences non fonctionnelles

- Mobile-first.
- Performance sur réseau mobile faible.
- Images compressées.
- Pages légères.
- Temps de chargement cible : moins de 3 secondes.
- Accessibilité de base.
- SEO de base.
- Sécurité des comptes.
- Traçabilité des commandes.
- Sauvegardes.
- Logs.
- Monitoring.

## 17. Stack technique recommandée

### Option recommandée

- Next.js full-stack.
- TypeScript.
- PostgreSQL.
- Prisma ou Drizzle.
- Tailwind CSS.
- NextAuth ou solution d’authentification adaptée.
- Wave / Orange Money / Stripe selon disponibilité.
- VPS Hostinger existant.
- Docker ou PM2 selon préférence.
- GitHub Actions pour CI/CD.

### Alternative

- Remix / React Router + backend séparé.
- SvelteKit + backend séparé.
- Astro pour le catalogue + application interactive séparée.

La recommandation reste Next.js full-stack pour la vitesse de livraison, la simplicité opérationnelle et la cohérence avec un VPS existant.

## 18. Architecture technique

```text
Client mobile / desktop
        |
        v
Next.js App
        |
        +--> API / Server Actions
        |
        +--> PostgreSQL
        |
        +--> Wave / Orange Money / Stripe
        |
        +--> WhatsApp / SMS / Email
        |
        +--> Yango (V1.1)
        |
        +--> VPS Hostinger
```

## 19. Roadmap de build

| Phase | Objectif | Livrable |
|---|---|---|
| Phase 0 | Cadrage | Docs, charte vendeuse, modèle de données |
| Phase 1 | Fondations | Auth, rôles, produits, catégories, images |
| Phase 2 | Catalogue | Fiche produit, variantes, stock, recherche |
| Phase 3 | Commande | Panier, checkout, livraison, frais |
| Phase 4 | Paiement | Wave, Orange Money, Stripe, virement, COD |
| Phase 5 | Vendeuses | Comptes, création produit, validation, dashboard |
| Phase 6 | Avis | Notes, avis, modération |
| Phase 7 | Notifications | WhatsApp, SMS, email |
| Phase 8 | Statistiques | Suivi ventes, clics, sources |
| Phase 9 | Lancement | Tests, sécurité, SEO, mise en ligne |
| Phase 10 | Yango | Intégration livraison |

## 20. Critères d’acceptation V1.0

- Un visiteur peut consulter un produit.
- Un visiteur peut voir les avis et la note.
- Un visiteur peut commander via WhatsApp.
- Un visiteur peut commander via le site.
- Un visiteur peut payer via Wave, Orange Money, carte, virement ou COD.
- Un visiteur peut voir les frais de livraison avant validation.
- Une vendeuse peut créer un produit.
- Un admin peut valider un produit.
- Une vendeuse peut voir ses commandes.
- Une vendeuse peut modifier son stock avec validation.
- Un admin peut voir les statistiques globales.
- Le site fonctionne sur mobile.
- Le site est rapide sur réseau mobile faible.
- Les commandes sont traçables.

## 21. Risques techniques

| Risque | Impact | Mitigation |
|---|---|---|
| Paiement mobile money complexe | Retard | Commencer par un canal, puis étendre |
| Reversements manuels | Erreurs | Traçabilité stricte |
| Images lourdes | Lenteur | Compression, CDN |
| Stock incohérent | Commandes impossibles | Règles de stock claires |
| Multi-vendeur dans une commande | Complexité | Modéliser dès le départ |
| Livraison Yango | Dépendance externe | Abstraction du provider |
| Sécurité des comptes | Fuite de données | Auth robuste, rôles, logs |

## 22. Questions ouvertes

- Quels produits électroniques précis le fondateur vendra-t-il ?
- Quel est le montant exact de livraison offerte ?
- Quelles sont les zones exactes de banlieue ?
- Quel PSP mobile money sera utilisé en priorité ?
- Quelle politique exacte de reversement sera appliquée ?
- Quelle est la politique de garantie pour les produits électroniques ?
- Quelle est la stratégie de contenu TikTok ?

---

*Ce document constitue la base du build plan. Il devra évoluer après les premières validations produit et les retours des vendeuses pilotes.*
