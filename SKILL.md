# My Roadmap to Becoming a Full Stack Developer: My Skill Trees
```mermaid
  stateDiagram-v2
    ProgrammingLanguages: Programming Languages
    Backend --> ProgrammingLanguages
      state Programming ProgrammingLanguages {
        C/C++
        CSharp:C#
        PHP
      }
    VersionControlSystems: Version Control Systems
    ProgrammingLanguages --> VersionControlSystems
      state VersionControlSystems {
        GitHub
      }
    Testing: Testing
    VersionControlSystems --> Testing
      state Testing {
        CICD: CI / CD
      }
    RelationalDatabases: Relational Databases
    Backend --> RelationalDatabases
    RelationalDatabases --> APIs
      state RelationalDatabases {
        MSSQL: MS SQL
        MySQL: MySQL 
      }
      state APIs {
        REST: REST
        JSONAPIs: JSON APIs
      }
    WebServers: Web Servers
    Backend --> WebServers
      state WebServers {
        Apache
      }
    ProgrammingLanguages --> Frameworks
      state Frameworks {
        Laravel:Laravel (PHP Framework)
        CodeIgniter:CodeIgniter (PHP Framework)
      }
    Laravel --> JSONAPIs
    Laravel --> MySQL
```
> - [C Developers Guide](../../../C-Developer-s-Guide)
>   - [Beginners](../../../C-Developer-s-Guide/tree/beginners)

> - [JavaScript Developers Guide](../../../JavaScript-Developer-s-Guide)
>   - [Beginners](../../../JavaScript-Developer-s-Guide/tree/anvanced)

```mermaid
  stateDiagram-v2
    Frontend --> PWAs
      state PWAs {
        Storage
        Notifications
      }
    Frontend --> Frameworks
      state Frameworks {
        React
      }
    VersionControlSystems: Version Control Systems
    Frameworks --> VersionControlSystems
      state VersionControlSystems {
        GitHub
      }
    Frontend --> APIs
      state APIs {
        Graphql: GraphQL
      }
    Frameworks --> Libraries
      state Libraries {
        StyledComponents: Styled Components
        Bootstrap: Bootstrap
      }
    TypeCheckers:Type Checkers
    Frameworks --> TypeCheckers
       state TypeCheckers {
        TypeScript: TypeScript
      }
```
> - [TypeScript Developers Guide](../../../TypeScript-Developer-s-Guide)
>   - [Beginners](../../../TypeScript-Developer-s-Guide/tree/beginners)

> - [React Examples](../../../react-examples)
>   - [Components: Popup](../../../react-examples/tree/components/popup)

```mermaid
  stateDiagram-v2
    SmartContracts: Smart Contracts
    Blockchain --> SmartContracts
    ProgrammingLanguages: Programming Languages
    SmartContracts --> ProgrammingLanguages
    state ProgrammingLanguages {
        Solidity
    }
    SmartContracts --> Testing
    state Testing {
        UnitTests: Unit Tests
        IntegrationTests: Integration Tests
        CodeCoverage: Code Coverage
    }
```
> - [Solidity Developers Guide](../../../Solidity-Developer-s-Guide)
>   - [Beginners](../../../Solidity-Developer-s-Guide/tree/beginners)

```mermaid
  stateDiagram-v2
    OperatingSystem: Operating system
    DevOps --> OperatingSystem
    Windows: Windows
    OperatingSystem --> Windows
    macOS: macOS
    OperatingSystem --> macOS
    note left of Windows : I usually use.
    note left of macOS : I usually use.
    Linux: Linux
    OperatingSystem --> Linux
    state Linux {
        Ubuntu: Ubuntu
        Oracle: Oracle
        KaliLinux: Kali
        Debian: Debian
    }
    CloudServices: Cloud Services
    Linux --> CloudServices
    Windows --> CloudServices
    state CloudServices {
        GoogleCloud: Google Cloud Computing Services
        OracleCloud: Oracle Cloud Infrastructure
        AWS: Amazon Web Services
    }
    CloudDesignPatterns: Cloud Design Patterns
    CloudServices --> CloudDesignPatterns
    state CloudDesignPatterns {
        DataManagement: DataManagement
        Managementandmonitoring: Management and monitoring
    }
```

## My Roadmap to Becoming a Full Stack Developer: My Projects

> - [Laravel 9 & React & TypeScript with CRM Project](../../../fnsoftworks-web-app)
> - [React & TypeScript with Ethereum dApp Project](../../../nft-minting-collection-app)
> 
