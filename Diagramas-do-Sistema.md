Esta página reúne os principais diagramas UML e de design de arquitetura desenvolvidos para o projeto Ohara Imóveis, organizados por tipo. Cada diagrama está disponível como imagem anexa para consulta.

## 1. Diagramas

### 1.1 Diagrama de Casos de Uso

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

### 1.2 Diagrama de Classes

🔸 1.2.1 Diagrama de Classes

![Diagrama de Classes](https://github.com/gabrafo/ohara-imoveis/blob/main/docs/Diagrama%20de%20Classes%20UML.png)

---

### 1.3 Diagramas de Pacotes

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

---

## 2. Localização dos Arquivos-Fonte
Os arquivos fonte e/ou editáveis dos diagramas (ex.: .png, .svg, ou equivalentes) estão disponíveis no repositório, na pasta `/docs`. Ademais, lá também teremos os arquivos-fonte de possíveis documentações do diagrama, como [essa](https://github.com/gabrafo/ohara-imoveis/wiki/Documento-de-Requisitos:-Casos-de-Uso).