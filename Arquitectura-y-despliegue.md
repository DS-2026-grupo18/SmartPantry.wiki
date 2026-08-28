## Arquitectura adoptada
Para este proyecto adoptamos una arquitectura de monolito en capas, basándonos en la estructura ABP Application (Layered). 

Vamos a trabajar con un único backend que se despliega todo junto, usando un solo repositorio de código y un mismo pipeline

A nivel interno el sistema mantiene una separación lógica bien marcada en distintas capas:
* **Presentación:** La interfaz con la que interactúa el usuario la implementamos en Angular.
* **HttpApi/Host:** Es la parte que se encarga de exponer la API para que se conecte el frontend y de inicializar la aplicación.
* **Aplicación:** Esta capa es la responsable de coordinar los distintos casos de uso de nuestro sistema.
* **Dominio:** Aca es donde esta el modelo conceptual y todas las reglas de negocio.
* **Infraestructura:** Usamos EntityFrameworkCore para resolver toda la persistencia y comunicación con la base de datos.

**Ventaja principal:** este enfoque nos reduce muchísimo la complejidad a la hora de desarrollar, probar y desplegar la aplicación durante lo que dura la cursada.

**Riesgo principal:** Tenemos que tener mucho cuidado con el acoplamiento interno. Si no respetamos que responsabilidad tiene cada capa, el código se puede enredar bastante.


## Diagrama UML de Componentes
<img width="733" height="751" alt="image" src="https://github.com/user-attachments/assets/bb92eaa9-aaa4-49cf-9abf-e14b0a079ee5" />

## Archivo editable
@startuml
skinparam componentStyle rectangle

package "Cliente" {
  [Angular] as angular
}

package "Backend" {
  [HttpApi/Host] as api
  [Application] as app
  [Domain] as domain
  [EntityFrameworkCore] as efcore
  [IProductProvider] as iprovider
}

database "Base de Datos" as db

cloud "Open Food Facts" as off

angular --> api : HTTP/REST
api --> app
app --> domain
app --> efcore
app --> iprovider
iprovider --> off : consume API
efcore --> db : consultas SQL

@enduml

## Diagrama UML de despliegue
<img width="776" height="612" alt="image" src="https://github.com/user-attachments/assets/42688b06-ff37-4a1b-97b9-7055b3316393" />

## Archivo editable 
@startuml
skinparam componentStyle rectangle

node "Dispositivo del usuario" as cliente {
  [Navegador (Angular)] as angular
}

node "Servidor de aplicación\n(ASP.NET Core + ABP)" as server {
  [Backend] as backend
}

node "Servidor de base de datos" as dbserver {
  database "SQL Server" as db
}

cloud "Open Food Facts" as off

cliente --> server : HTTPS
server --> dbserver
server --> off : HTTPS

@enduml




