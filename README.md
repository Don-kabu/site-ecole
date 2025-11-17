# École Excellence - Site Web Vitrine

Un site web vitrine moderne pour une école développé en PHP pur avec Bootstrap 5 CDN.

## 🎯 Aperçu du Projet

École Excellence est un site web vitrine complet présentant une institution éducative avec :
- Pages d'information sur l'école
- Catalogue de programmes de formation
- Système de contact intégré
- Interface d'administration pour la gestion du contenu

## 🚀 Fonctionnalités

### Pages Publiques
- **Accueil** : Présentation générale avec statistiques et programmes phares
- **À Propos** : Histoire, mission, équipe et valeurs de l'école
- **Programmes** : Catalogue complet des formations avec filtres et inscriptions
- **Contact** : Formulaire de contact, informations pratiques et FAQ

### Interface d'Administration
- Dashboard avec statistiques en temps réel
- Gestion des étudiants et programmes
- Messages et demandes de contact
- Interface responsive et sécurisée

## 🛠️ Technologies Utilisées

- **Backend** : PHP 8+ (pur, sans framework)
- **Frontend** : HTML5, CSS3, JavaScript ES6+
- **Framework CSS** : Bootstrap 5.3.2 (CDN)
- **Icons** : Bootstrap Icons
- **Design** : Responsive, mobile-first
- **Architecture** : Structure modulaire avec includes

## 📁 Structure du Projet

```
École-Excellence/
├── 📁 admin/                  # Interface d'administration
│   ├── index.php             # Page de connexion admin
│   ├── dashboard.php          # Dashboard principal
│   └── logout.php             # Déconnexion
├── 📁 assets/                 # Ressources statiques
│   ├── 📁 css/
│   │   └── style.css          # Styles personnalisés
│   ├── 📁 js/
│   │   └── main.js            # JavaScript principal
│   └── 📁 images/             # Images du site
├── 📁 includes/               # Composants réutilisables
│   ├── header.php             # En-tête avec navigation
│   └── footer.php             # Pied de page
├── index.php                  # Page d'accueil
├── about.php                  # Page à propos
├── programs.php               # Page programmes
├── contact.php                # Page contact
└── README.md                  # Documentation
```

## 🔧 Installation et Configuration

### Prérequis
- PHP 8.0+ installé sur votre système
- Navigateur web moderne
- Éditeur de code (VS Code recommandé)

### Installation Rapide

1. **Cloner ou télécharger le projet**
   ```bash
   git clone [url-du-repo]
   cd ecole-excellence
   ```

2. **Démarrer le serveur PHP intégré**
   ```bash
   php -S localhost:8000
   ```

3. **Accéder au site**
   - Site web : http://localhost:8000
   - Administration : http://localhost:8000/admin

### Identifiants d'Administration
```
Utilisateur : admin
Mot de passe : admin123
```
> ⚠️ **Important** : Changez ces identifiants en production !

## 🎨 Personnalisation

### Couleurs et Styles
Modifiez le fichier `assets/css/style.css` pour personnaliser :
- Couleurs de marque (variables CSS)
- Typographie
- Animations et transitions
- Responsive breakpoints

### Contenu
- **Textes** : Modifiez directement dans les fichiers PHP
- **Images** : Remplacez les placeholders dans `/assets/images/`
- **Programmes** : Éditez `programs.php` pour ajouter/modifier les formations

## 📱 Fonctionnalités Responsives

- Design mobile-first
- Navigation adaptative avec menu hamburger
- Cartes et grilles flexibles
- Images optimisées pour tous les écrans
- Formulaires tactiles améliorés

## 🔐 Sécurité

### Mesures Implémentées
- Sessions PHP sécurisées
- Validation des données de formulaire
- Protection XSS avec `htmlspecialchars()`
- Vérification des permissions d'administration

### Recommandations Production
- [ ] Changer les identifiants admin par défaut
- [ ] Utiliser HTTPS
- [ ] Implémenter un système de mots de passe robuste
- [ ] Ajouter la protection CSRF
- [ ] Configurer les en-têtes de sécurité

## 🌐 Support Navigateurs

✅ **Supportés** :
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 📈 Performance

- **Bootstrap CDN** pour un chargement optimisé
- **CSS/JS minifiés** en production
- **Images optimisées** et lazy loading
- **Cache navigateur** configuré

## 🚀 Déploiement

### Hébergement Web Classique
1. Uploadez tous les fichiers via FTP
2. Configurez les permissions PHP
3. Modifiez les identifiants admin
4. Testez toutes les fonctionnalités

### Serveur VPS/Dédié
```bash
# Exemple avec Apache
sudo cp -r . /var/www/html/ecole-excellence/
sudo chown -R www-data:www-data /var/www/html/ecole-excellence/
sudo systemctl reload apache2
```

## 🤝 Contribution

Pour contribuer au projet :
1. Forkez le repository
2. Créez une branche feature (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add AmazingFeature'`)
4. Pushez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

## 📝 Roadmap

### Version 2.0 Prévue
- [ ] Système de base de données MySQL
- [ ] Gestion avancée des utilisateurs
- [ ] Calendrier des événements
- [ ] Blog intégré
- [ ] Multilingue (FR/EN)
- [ ] API REST

### Améliorations Futures
- [ ] Progressive Web App (PWA)
- [ ] Intégration paiement en ligne
- [ ] Chat en temps réel
- [ ] Notifications push
- [ ] Analytics avancés

## 📞 Support

Pour toute question ou support :
- **Email** : contact@ecole-excellence.fr
- **Documentation** : Consultez ce README
- **Issues** : Utilisez le système d'issues GitHub

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

## 🏆 Crédits

Développé avec ❤️ pour démontrer les bonnes pratiques en développement web PHP moderne.

**Technologies utilisées** :
- [Bootstrap 5](https://getbootstrap.com/) - Framework CSS
- [Bootstrap Icons](https://icons.getbootstrap.com/) - Icônes
- [PHP](https://www.php.net/) - Langage backend

**Inspirations design** :
- Material Design Guidelines
- Tendances UX/UI 2023
- Accessibilité WCAG 2.1

---

*Dernière mise à jour : Novembre 2025*