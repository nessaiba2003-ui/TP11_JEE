# TP 11 : Authentification Spring Security avec JDBC / JPA

## 🎯 Objectif
L'objectif de ce TP est de passer d'une gestion des utilisateurs "en mémoire" (**InMemoryUserDetailsManager**) à une gestion persistante dans une base de données relationnelle (**MySQL**). Nous utilisons **Spring Data JPA** pour interroger la base et charger les informations utilisateur (identifiants et rôles) au moment du login.

## 🚀 Concept Clé
Contrairement aux méthodes temporaires où les comptes disparaissent au redémarrage de l'application, cette approche permet :
*   **Persistance** : Les utilisateurs sont stockés durablement.
*   **Sécurité** : Gestion des mots de passe hachés avec BCrypt.
*   **Flexibilité** : Attribution de rôles dynamiques via une relation Many-to-Many.

## 🛠️ Architecture du projet
Le projet est structuré autour des composants suivants :
*   **Entités** : `User` et `Role` mappés aux tables MySQL via JPA.
*   **Repositories** : Interfaces héritant de `JpaRepository` pour l'accès aux données.
*   **Service personnalisé** : Implémentation de l'interface `UserDetailsService` pour charger l'utilisateur depuis la base de données.
*   **Configuration de sécurité** : Utilisation d'un `DaoAuthenticationProvider` pour orchestrer le processus d'authentification.

<img width="1871" height="772" alt="Screenshot 2026-03-27 185211" src="https://github.com/user-attachments/assets/c8ac26e5-b548-4792-81f2-41f903b18556" />
<img width="1896" height="783" alt="Screenshot 2026-03-27 185229" src="https://github.com/user-attachments/assets/cacacb55-2daa-45f0-a6e3-e74bbbac18b8" />
<img width="1919" height="798" alt="Screenshot 2026-03-27 185249" src="https://github.com/user-attachments/assets/789a7606-862c-4c2f-9ab6-7c2b92cf9d35" />
<img width="1895" height="764" alt="Screenshot 2026-03-27 185312" src="https://github.com/user-attachments/assets/11e957de-32a6-4633-8eb3-657d66a908f9" />

