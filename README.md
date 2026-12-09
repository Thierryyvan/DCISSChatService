# DCISS Chat Service

[![Java](https://img.shields.io/badge/Java-11%2B-orange)](https://www.java.com/) [![Maven](https://img.shields.io/badge/build-Maven-blue)](https://maven.apache.org/) [![License](https://img.shields.io/badge/license-GPL--3.0-blue)](./COPYING)

A client-server messaging application developed as part of the **DCISS** coursework at **Université Grenoble Alpes**. The project demonstrates TCP socket communication, concurrent message handling, and group messaging in Java.

## 🇫🇷 Présentation

DCISS Chat Service est une application de messagerie reposant sur une architecture client-serveur. Un serveur central gère les connexions et distribue les messages entre utilisateurs ou au sein de groupes.

Le projet met en pratique la programmation réseau en Java, les échanges de données via des sockets TCP et la gestion de traitements concurrents.

### Fonctionnalités

- Connexion d'un client au serveur et attribution automatique d'un identifiant lorsqu'il se connecte sans identifiant.
- Envoi de messages privés entre utilisateurs.
- Création de groupes et envoi de messages à leurs membres.
- Ajout et retrait de membres, ainsi que suppression de groupes.
- Réception asynchrone des messages côté client.
- Mise en file d'attente des messages à transmettre à chaque utilisateur.
- Sauvegarde et restauration de l'état du serveur via sérialisation Java (server.dat).

### Technologies

- **Java 11+**
- **Maven**
- **Sockets TCP** (java.net)
- **Concurrence** : threads, ExecutorService, BlockingQueue
- **Sérialisation Java** pour la sauvegarde de l'état

### Architecture

Le code est organisé en trois parties principales :

| Package | Responsabilité |
| --- | --- |
| client | Connexion au serveur, envoi des paquets et réception asynchrone des messages. |
| server | Gestion des utilisateurs et des groupes, routage des messages et persistance de l'état. |
| common | Structures et types de messages partagés entre client et serveur. |

Le serveur écoute sur le port **1666**. Un identifiant client égal à **0** demande au serveur d'attribuer un nouvel identifiant. Les identifiants de groupes sont négatifs.

### Prérequis

- JDK 11 ou supérieur
- Maven
- Deux terminaux pour lancer le serveur et au moins un client

### Installation et lancement

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/Thierryyvan/DCISSChatService.git
   cd DCISSChatService
   ```

2. Compiler le projet et générer le JAR avec ses dépendances :

   ```bash
   mvn clean package
   ```

3. Dans un premier terminal, démarrer le serveur :

   ```bash
   java -cp target/chatservice-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.uga.miashs.dciss.chatservice.server.ServerMsg
   ```

4. Dans un deuxième terminal, démarrer un client :

   ```bash
   java -cp target/chatservice-0.0.1-SNAPSHOT-jar-with-dependencies.jar fr.uga.miashs.dciss.chatservice.client.ClientMsg
   ```

Le client se connecte à localhost:1666 par défaut. Pour tester une conversation, lance plusieurs clients dans des terminaux distincts.

### Commandes du client

| Commande | Description |
| --- | --- |
| /msg | Envoyer un message privé à un utilisateur (son identifiant est demandé). |
| /group | Créer un groupe en indiquant le nombre de membres et leurs identifiants. |
| /gmsg | Envoyer un message à un groupe (identifiant du groupe demandé). |
| /groups | Afficher les groupes connus du client. |
| /add | Ajouter un utilisateur à un groupe. |
| /remove | Retirer un utilisateur d'un groupe. |
| /delete | Supprimer un groupe. |
| /quit | Fermer la session client. |

---

## 🇬🇧 English

DCISS Chat Service is a Java client-server messaging application developed as part of the **DCISS** coursework at **Université Grenoble Alpes**. A central server manages client connections and routes messages between individual users or group members.

### Features

- Client connections with automatic user ID assignment.
- Private messaging between users.
- Group creation and group messaging.
- Adding and removing group members, and deleting groups.
- Asynchronous message reception on the client side.
- Per-user outgoing message queues.
- Server state persistence using Java serialization (server.dat).

### Tech stack

- **Java 11+** and **Maven**
- TCP sockets (java.net)
- Java concurrency: threads, ExecutorService, and BlockingQueue
- Java object serialization for server state persistence

### Project structure

- **client**: server connection, packet sending, and asynchronous message reception.
- **server**: user and group management, message routing, and state persistence.
- **common**: packet data structures and message types shared by client and server.

### Run locally

Follow the installation and launch commands in the French section above. Start the server first, then launch one or more clients. The default server address is localhost:1666.

The client commands are /msg, /group, /gmsg, /groups, /add, /remove, /delete, and /quit.

## License

This project includes the **GNU General Public License v3.0**. See [COPYING](./COPYING) for the license text.
