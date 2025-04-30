

```mermaid
---
title: DIAGRAMA DE CLASSE
---
classDiagram  
  class ClientApplication {
    PORT: int
    CHUNK_SIZE: int
    FILE_STORAGE_PATH: String
    main(args: String[])
  }
  class ClientConnection {
    clientSocket: Socket
    run()
  }
  class Config {
    restTemplate(): RestTemplate
  }
  class WebConfig {
    addResourceHandlers(registry: ResourceHandlerRegistry)
    addCorsMappings(registry: CorsRegistry)
  }
  class Arquivo {
    fileName: String
    ipAddress: String
    port: int
    Arquivo(fileName: String, ipAddress: String, port: int)
  }
  class ClientController {
    restTemplate: RestTemplate
    clientService: ClientService
    uploadFile(fileName: String): String
    uploadFileName(fileName: String): String
    downloadFile(fileName: String, ipAddress: String, port: int, startByte: long, chunkSize: int): String
    listFiles(): ResponseEntity<List<Arquivo>>
  }
  class ClientService {
    FileCpath: String
    SERVER_ADDRESS: String
    SERVER_PORT: int
    clientPort: int
    CHUNK_SIZE: int
    socket: Socket
    out: DataOutputStream
    in: DataInputStream
    uploadFile(fileName: String)
    uploadFileName(fileName: String)
    downloadFile(fileName: String, ipAddress: String, port: int, startByte: long, chunkSize: int)
    saveFile(fileName: String, fileData: byte[])
    listarArquivos(): List<Arquivo>
  }
  class ServerApplication {
    PORT: int
    FILE_STORAGE_PATH: String
    main(args: String[])
  }
  class ServerConnection {
    clientSocket: Socket
    run()
  }
  class ServerApplicationTests {
    contextLoads()
  }

  ClientApplication -- ServerApplication
  ClientApplication -- ClientConnection
  ClientApplication -- ClientService
  ClientService -- ClientConnection
  ClientService -- ClientController
  ClientService -- ServerConnection
  ClientService -- Arquivo
  ClientService -- Config
  ClientService -- WebConfig
  ClientController -- Arquivo
  ServerApplication -- ServerConnection
  ServerApplication -- Arquivo
  Config -- RestTemplate
  WebConfig -- ResourceHandlerRegistry
  WebConfig -- CorsRegistry
```





```
---
title: DIAGRAMA DE CLASSE
---

classDiagram
  class ClientApplication {
    PORT: int
    CHUNK_SIZE: int
    FILE_STORAGE_PATH: String
    main(args: String[])
  }
  class ClientConnection {
    clientSocket: Socket
    run()
  }
  class Config {
    restTemplate(): RestTemplate
  }
  class WebConfig {
    addResourceHandlers(registry: ResourceHandlerRegistry)
    addCorsMappings(registry: CorsRegistry)
  }
  class Arquivo {
    fileName: String
    ipAddress: String
    port: int
    Arquivo(fileName: String, ipAddress: String, port: int)
  }
  class ClientController {
    restTemplate: RestTemplate
    clientService: ClientService
    uploadFile(fileName: String): String
    uploadFileName(fileName: String): String
    downloadFile(fileName: String, ipAddress: String, port: int, startByte: long, chunkSize: int): String
    listFiles(): ResponseEntity<List<Arquivo>>
  }
  class ClientService {
    FileCpath: String
    SERVER_ADDRESS: String
    SERVER_PORT: int
    clientPort: int
    CHUNK_SIZE: int
    socket: Socket
    out: DataOutputStream
    in: DataInputStream
    uploadFile(fileName: String)
    uploadFileName(fileName: String)
    downloadFile(fileName: String, ipAddress: String, port: int, startByte: long, chunkSize: int)
    saveFile(fileName: String, fileData: byte[])
    listarArquivos(): List<Arquivo>
  }
  class ServerApplication {
    PORT: int
    FILE_STORAGE_PATH: String
    main(args: String[])
  }
  class ServerConnection {
    clientSocket: Socket
    run()
  }
  class ServerApplicationTests {
    contextLoads()
  }

  ClientApplication -- ServerApplication
  ClientApplication -- ClientConnection
  ClientApplication -- ClientService
  ClientService -- ClientConnection
  ClientService -- ClientController
  ClientService -- ServerConnection
  ClientService -- Arquivo
  ClientService -- Config
  ClientService -- WebConfig
  ClientController -- Arquivo
  ServerApplication -- ServerConnection
  ServerApplication -- Arquivo
  Config -- RestTemplate
  WebConfig -- ResourceHandlerRegistry
  WebConfig -- CorsRegistry
```
