# changeorg

**Español** | [English](#english)

Cliente y servidores de una plataforma de peticiones estilo Change.org, hechos en el ciclo de DAM: dos versiones del cliente Ionic/Angular y cuatro servidores (tres con Express y MongoDB, y uno con Spring Boot y MySQL). Cada servidor expone una API distinta; el README de cada carpeta dice con cuál encaja cada cliente.

| Carpeta | Qué es | Periodo |
|---|---|---|
| [`cliente-ionic`](cliente-ionic/) | App móvil con Ionic y Angular 15 (mayo de 2023, ciclo de DAM) para crear y gestionar peticiones, al estilo de Change.org. Se parte de [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app). Su servidor es [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg). | 2023-05 |
| [`cliente-ionic-crud`](cliente-ionic-crud/) | App móvil con Ionic y Angular (mayo de 2023, ciclo de DAM) que gestiona un listado de canciones (nombre y artista) con altas, ediciones y bajas. Es la base sobre la que después hice [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg). | 2023-05 |
| [`servidor-express`](servidor-express/) | Servidor REST en Node.js con Express y MongoDB (mayo de 2023, ciclo de DAM) para la app [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg). Ofrece el CRUD de peticiones (título y descripción) con Mongoose. | 2023-05 |
| [`servidor-express-crud`](servidor-express-crud/) | Servidor REST en Node.js con Express y MongoDB (mayo de 2023, ciclo de DAM) para la app [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app). Ofrece el CRUD de canciones (nombre y artista) con Mongoose. | 2023-05 |
| [`servidor-node-usuarios`](servidor-node-usuarios/) | API REST en Node.js con Express y MongoDB (mayo de 2023, ciclo de DAM), pensada como servidor de una app de peticiones al estilo de Change.org. Está a medias: solo la parte de usuarios está conectada. | 2023-04 / 2023-05 |
| [`servidor-spring`](servidor-spring/) | API REST en Spring Boot 2.7 (Java 17, JPA/Hibernate, MySQL) para una plataforma de peticiones estilo Change.org: usuarios, categorías y peticiones con firmas y archivos adjuntos. Es la base de servidor que el profesor entregó en la asignatura de Acceso a Datos (diciembre de 2022); el cliente que se conecta a una API de este tipo está en [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg) e [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg). | 2022-12 |

Cada carpeta conserva su propio README, licencia y `.gitignore`. El historial de commits de cada proyecto original está incluido en este repositorio. La licencia MIT no cubre `servidor-spring`, que es código del profesor.

---

## English

A Change.org-style petition platform built during my DAM course: two versions of the Ionic/Angular client and four servers (three with Express and MongoDB, and one with Spring Boot and MySQL). Each server exposes a different API; each folder README says which client fits it.

| Folder | What it is | Period |
|---|---|---|
| [`cliente-ionic`](cliente-ionic/) | A mobile app with Ionic and Angular 15 (May 2023, DAM vocational course) to create and manage petitions, Change.org style. It starts from [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app). Its server is [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg). | 2023-05 |
| [`cliente-ionic-crud`](cliente-ionic-crud/) | A mobile app with Ionic and Angular (May 2023, DAM vocational course) that manages a list of songs (name and artist) with create, edit and delete. It is the base I later used for [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg). | 2023-05 |
| [`servidor-express`](servidor-express/) | A REST server in Node.js with Express and MongoDB (May 2023, DAM vocational course) for the [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg) app. It offers a CRUD for petitions (title and description) with Mongoose. | 2023-05 |
| [`servidor-express-crud`](servidor-express-crud/) | A REST server in Node.js with Express and MongoDB (May 2023, DAM vocational course) for the [ionic-angular-crud-app](https://github.com/IkerAbad/ionic-angular-crud-app) app. It offers a CRUD for songs (name and artist) with Mongoose. | 2023-05 |
| [`servidor-node-usuarios`](servidor-node-usuarios/) | A REST API in Node.js with Express and MongoDB (May 2023, DAM vocational course), meant as the server of a Change.org style petitions app. It is unfinished: only the users part is wired up. | 2023-04 / 2023-05 |
| [`servidor-spring`](servidor-spring/) | Spring Boot 2.7 REST API (Java 17, JPA/Hibernate, MySQL) for a Change.org-style petition platform: users, categories and petitions with signatures and attached files. It is the server base my teacher handed out in the Data Access course (December 2022); matching clients are [backend_ionic_changeorg](https://github.com/IkerAbad/backend_ionic_changeorg) and [ionic_changeorg](https://github.com/IkerAbad/ionic_changeorg). | 2022-12 |

Each folder keeps its own README, license and `.gitignore`. The commit history of every original project is included in this repository. The MIT license does not cover `servidor-spring`, which is my teacher's code.
