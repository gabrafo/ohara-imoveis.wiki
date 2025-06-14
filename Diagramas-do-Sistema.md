Esta página reúne os principais diagramas UML e de design de arquitetura desenvolvidos para o projeto Ohara Imóveis, organizados por tipo. Cada diagrama está disponível como imagem anexa para consulta.

## 1. Diagramas

### 1.1. Diagrama de Casos de Uso

🔸 1.1.1 Caso de Uso

Código-fonte do diagrama:
```plantuml
@startuml
' --- Direção e Estilo ---
left to right direction
skinparam packageStyle rectangle

' --- Atores ---
' A hierarquia de generalização representa os níveis de permissão.
actor Cliente
actor Corretor
actor Administrador

Corretor --|> Cliente
Administrador --|> Corretor

' --- Casos de Uso do Sistema ---
rectangle "Sistema Imobiliário" {

  ' --- Notas Explicativas ---
  note as GeneralNote
    **Convenção de Nomenclatura:**
    O termo "**Gerenciar**" nos casos de uso refere-se ao
    conjunto completo de operações CRUD:
    (Cadastrar, Consultar, Alterar e Excluir).
  end note

  note as AuthNote
    **Requisito de Autenticação:**
    A funcionalidade "Buscar Propriedades" é pública.
    Todas as outras funcionalidades exigem que o
    usuário esteja devidamente autenticado.
  end note

  ' --- Módulos e Funcionalidades ---
  package "Propriedades" {
    usecase "Buscar Propriedades" as (SearchProperties)
    usecase "Gerenciar Propriedades" as (ManageProperties)
    usecase "Gerenciar Características de Propriedades" as (ManageFeatureTypes)
    usecase "Gerenciar Proprietários" as (ManageOwners)
  }

  package "Visitas" {
    usecase "Gerenciar Minhas Visitas" as (ManageSelfVisits)
    usecase "Gerenciar Todas as Visitas" as (ManageAllVisits)
  }

  package "Usuários" {
    usecase "Gerenciar Meus Dados" as (ManageSelf)
    usecase "Gerenciar Todos os Usuários" as (ManageAllUsers)
  }

}

(ManageProperties) <.. (ManageFeatureTypes) : <<extend>>

' --- Relações Atores e Casos de Uso ---
' Cliente
Cliente --> (SearchProperties)
Cliente --> (ManageSelfVisits)
Cliente --> (ManageSelf)

' Corretor (herda as funções de Cliente)
Corretor --> (ManageProperties)
Corretor --> (ManageOwners)
Corretor --> (ManageFeatureTypes)

' Administrador (herda as funções de Corretor)
Administrador --> (ManageAllUsers)
Administrador --> (ManageAllVisits)

@enduml
```

![Diagrama de Caso de Uso](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Casos%20de%20Uso.svg)

**OBS**: Maiores informações sobre a documentação do diagrama estão disponíveis [aqui](https://github.com/gabrafo/ohara-imoveis/wiki/Documento-de-Requisitos:-Casos-de-Uso).

---

### 1.2. Diagrama de Classes

🔸 1.2.1 Diagrama de Classes

![Diagrama de Classes](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Classes%20UML.png)

---

### 1.3. Diagramas de Pacotes

🔸 1.3.1 Pacotes - Backend

Código-fonte do diagrama:
```plantuml
@startuml
' Diagrama de Pacotes - Ohara Imóveis API

top to bottom direction

' Pacote de autenticação e autorização
package "Auth" <<application service>> {
  [AuthController]
  [AuthService]
  [Guards]
  [Strategies]
}

' Pacote de usuários
package "Users" <<domain service>> {
  [UsersController]
  [UsersService]
  package "entity" as entitiesUsers {
    [User]
  }
}

' Pacote de imóveis
package "Properties" <<domain service>> {
  [PropertyController]
  [PropertyService]
  package "entity" as entitiesProperties {
    [Property]
    [Owner]
    [PropertyFeature]
    [FeatureType]
    [Address]
  }
}

' Pacote de visitas
package "Visits" <<domain service>> {
  [VisitController]
  [VisitService]
  package "entity" as entitiesVisits {
    [Visit]
  }
}

' Pacote comum (enums, validadores, utilitários)
package "Common" <<shared kernel>> {
  [Enums]
  [Validators]
}

' Dependências entre pacotes
Auth ..> Users : <<usa>>
Auth ..> Common : <<usa>>
Users ..> Common : <<usa>>
Properties ..> Users : <<referencia proprietário>>
Properties ..> Common : <<usa enums/validators>>
Visits ..> Users : <<referencia visitante>>
Visits ..> Properties : <<referencia imóvel>>
Visits ..> Common : <<usa enums>>

' Observação sobre DTOs
note as note
  DTOs (Data Transfer Objects) são
  definidos por pacote, seguindo o padrão:
  src/<modulo>/dto/request|response
end note

@enduml
```

![Diagrama de Pacotes (Backend)](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Pacotes%20(Backend).svg)

🔸 1.3.2 Pacotes - Frontend

Código-fonte do diagrama:
```plantuml
@startuml
' Diagrama de Pacotes - Ohara Imóveis Frontend

' Pacote de autenticação
package "Auth" <<feature>> {
  [LoginScreen]
  [RegisterScreen]
  [AuthService] as AuthAPI
}

' Pacote principal
package "Home" <<feature>> {
  [HomeScreen]
  [HomeComponents]
}

' Pacote de imóveis (planejado)
package "Properties" <<feature>> {
  [PropertyManagementScreen]
  [PropertyDetailsScreen]
  [PropertySearchScreen]
  [PropertyService] as PropertyAPI
}

' Pacote de visitas (planejado)
package "Visits" <<feature>> {
  [VisitManagementScreen]
  [VisitService] as VisitAPI
}

' Pacote de clientes (planejado)
package "Clients" <<feature>> {
  [ClientManagementScreen]
  [ClientService] as ClientAPI
}

' Pacote comum (componentes, serviços, utilitários)
package "Common" <<shared>> {
  [Components]
  [Utils]
  [Types]
  [Assets]
}

' Pacote de API
package "API" <<shared>> {
  [HttpClient]
  [ApiConfig]
  [Interceptors]
}

' Dependências entre pacotes
Auth ..> API : <<usa>>
Home ..> Common : <<usa>>
Properties ..> Common : <<usa>>
Properties ..> API : <<usa>>
Visits ..> Common : <<usa>>
Visits ..> API : <<usa>>
Clients ..> Common : <<usa>>
Clients ..> API : <<usa>>

' Observação sobre estrutura
note as note
  Estrutura atual do projeto:
  - Implementando: Auth e Home
  - Planejado: Properties, Visits e Clients
  - Usando React + TypeScript + Vite
  - Services são responsáveis pela comunicação com a API
end note

@enduml
```

![Diagrama de Pacotes (Frontend)](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Pacotes%20(Frontend).svg)

---

### 1.4. Diagrama de Implantação

🔸 1.4.1 Diagrama de Implantação

Código-fonte do diagrama:
```plantuml
@startuml

title Diagrama de Implantação - Ambiente de Desenvolvimento Local

node "Máquina do Desenvolvedor (localhost)" as DevMachine {
  
  node "Docker Engine" as Docker {
    
    artifact "API Backend (NestJS com Express)" as ApiContainer {
      component "[Node.js Runtime]" as NodeRuntime {
        component "[Servidor Express.js]" as ExpressServer {
          component "[NestJS App]" as NestApp
        }
      }
      note right
        Escuta na porta 8000
      end note
    }

    database "Container do Banco de Dados" as DbContainer {
      component "[PostgreSQL]" as PostgresDB
      note right
        Escuta na porta 5432
      end note
    }
  }

  artifact "Navegador Web" as Browser
  
  component "Frontend (Vite Dev Server)" as ViteServer {
    component "[React App]"
    note left
      Roda em 'npm run dev'
      Escuta na porta 5173
    end note
  }
}

' --- Definição das Relações de Comunicação ---

Browser -right-> ViteServer : "HTTP (Acessa o site)\nlocalhost:5173"

' O JavaScript do navegador faz as chamadas à API
Browser ..> ApiContainer : "HTTP (Chamadas à API via CORS)\nlocalhost:8000"

' A API comunica com o banco de dados dentro da rede Docker
ApiContainer <--> DbContainer : "TCP/IP (Protocolo Postgres)\ndb:5432"


@enduml
```

![Diagrama de Implantação](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Implanta%C3%A7%C3%A3o.svg)

---

### 1.5. Diagrama de Sequência

🔸 1.5.1 Diagrama de Sequência - RF001

Código-fonte do diagrama:
```plantuml
@startuml
!theme materia

' =================================================================
' Diagrama de Sequência 1: RF001 - Cadastro de Usuário pelo Admin
' =================================================================

title Diagrama de Sequência - RF001: Admin Cria um Novo Usuário

actor "Administrador" as Admin
participant "<<Controller>>\nUsersController" as UsersController
participant "<<Service>>\nUsersService" as UsersService
participant "<<Repository>>\nUserRepository" as UserRepo
database "Banco de Dados" as DB

Admin -> UsersController : 1. POST /users com CreateUserDto
activate UsersController

UsersController -> UsersService : 2. create(dto)
activate UsersService

' O serviço agora é responsável por verificar duplicados
UsersService -> UserRepo : 3. findOne({ where: { email } })
activate UserRepo
UserRepo -> DB : 4. SELECT * FROM users WHERE email = ...
DB --> UserRepo : 5. Retorna nulo (e-mail não existe)
deactivate DB
deactivate UserRepo

UsersService -> UserRepo : 6. findOne({ where: { phone } })
activate UserRepo
UserRepo -> DB : 7. SELECT * FROM users WHERE phone = ...
DB --> UserRepo : 8. Retorna nulo (telefone não existe)
deactivate DB
deactivate UserRepo


UsersService -> UserRepo : 9. create(dto)
activate UserRepo
UserRepo --> UsersService : 10. Retorna nova instância de User
deactivate UserRepo

UsersService -> UserRepo : 11. save(newUser)
activate UserRepo
UserRepo -> DB : 12. INSERT INTO users (...)
DB --> UserRepo : 13. Retorna usuário criado com ID
deactivate DB
UserRepo --> UsersService : 14. Retorna User completo
deactivate UserRepo

UsersService --> UsersController : 15. Retorna User completo (sem a senha)
deactivate UsersService

note right of UsersController
  O Controller remove os campos
  sensíveis (password, tokenVersion)
  antes de retornar a resposta.
end note

UsersController --> Admin : 16. Resposta 201 Created com os dados do usuário criado
deactivate UsersController

@enduml
```

![Diagrama de Sequência - RF001](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Sequ%C3%AAncia%20-%20RF001.svg)

🔸 1.5.2 Diagrama de Sequência - RF005

Código-fonte do diagrama:
```plantuml
@startuml
!theme materia

' =================================================================
' Diagrama de Sequência 2: RF005 - Cliente Agenda uma Visita
' =================================================================

title Diagrama de Sequência - RF005: Agendar Visita

actor "Cliente" as Customer
participant "<<Controller>>\nVisitsController" as VisitsController
participant "<<Service>>\nVisitsService" as VisitsService
participant "<<Repository>>\nPropertiesRepository" as PropertiesRepo
participant "<<Repository>>\nVisitsRepository" as VisitsRepo
database "Banco de Dados" as DB

Customer -> VisitsController : 1. POST /visits com AgendarVisitaDto\n(inclui propertyId, dateTime)
activate VisitsController

VisitsController -> VisitsService : 2. scheduleVisit(dto, user.userId)
activate VisitsService

' O serviço primeiro verifica se a propriedade existe e está disponível
VisitsService -> PropertiesRepo : 3. findOneAvailable(dto.propertyId)
activate PropertiesRepo
PropertiesRepo -> DB : 4. SELECT * FROM properties WHERE id = ... AND status = 'Disponível'
DB --> PropertiesRepo : 5. Retorna dados da Propriedade
deactivate DB
PropertiesRepo --> VisitsService : 6. Retorna a Propriedade
deactivate PropertiesRepo

' Em seguida, verifica se já não há uma visita no mesmo horário para aquele imóvel
VisitsService -> VisitsRepo : 7. findByPropertyAndDateTime(dto.propertyId, dto.dateTime)
activate VisitsRepo
VisitsRepo -> DB : 8. SELECT * FROM visits WHERE propertyId = ... AND dateTime = ...
DB --> VisitsRepo : 9. Retorna nulo (horário livre)
deactivate DB
VisitsRepo --> VisitsService : 10. Retorna nulo
deactivate VisitsRepo

' Com tudo validado, a visita é criada
VisitsService -> VisitsRepo : 11. create({ propertyId, userId, dateTime })
activate VisitsRepo
VisitsRepo --> VisitsService : 12. Retorna nova instância de Visit
deactivate VisitsRepo

VisitsService -> VisitsRepo : 13. save(newVisit)
activate VisitsRepo
VisitsRepo -> DB : 14. INSERT INTO visits (...)
DB --> VisitsRepo : 15. Retorna visita criada com ID
deactivate DB
VisitsRepo --> VisitsService : 16. Retorna Visit completa
deactivate VisitsRepo

VisitsService --> VisitsController : 17. Retorna Visit confirmada
deactivate VisitsService

VisitsController --> Customer : 18. Resposta 201 Created com os dados da visita
deactivate VisitsController

@enduml
```

![Diagrama de Sequência - RF005](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/DIagrama%20de%20Sequ%C3%AAncia%20-%20RF005.svg)

---

## 2. Localização dos Arquivos-Fonte
Os arquivos fonte e/ou editáveis dos diagramas (ex.: .png, .svg, ou equivalentes) estão disponíveis no repositório, na pasta `/docs`. Ademais, lá também teremos os arquivos-fonte de possíveis documentações do diagrama, como [essa](https://github.com/gabrafo/ohara-imoveis/wiki/Documento-de-Requisitos:-Casos-de-Uso).