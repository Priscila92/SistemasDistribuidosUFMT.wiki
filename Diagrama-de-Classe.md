[![](https://mermaid.ink/img/pako:eNq9Vm1v2jAQ_itRPoFE_0BUVcpCOtBYQQnbpC4TcpMDLBLbsx02VvW_z4kDOImBSZX2CXz33Otj3-XVTWkGruemORJijNGGoyIhjlOfnSDHQKTPWI5TJDElzmuldJzFPFp6DiZSH4PJl6dPq3j6HBrCx-ksXMXLeeR_DFcLfznxnFhyTDZaXSBMBohvxFH8_cew0rx1wweUEEjN6Gktj2m6A6ms61-t4SUZ9LxQssaboy0HIZdQsBxJGAw9JzLOHcNv8NK2RVmm4LTkKUwQyXLgYsBhg4Xkh9qTqYoaxfBkG1AuPiPGVK2mXSVugY0UfP6zxHt6TGCNc3hCBbQ7iZmfZaou0RYzyqVBR-Nq0PUx6tuPzrYXKZGc5qpKW1v7TT1RBnyPUwUIzKNGlCynKHtU2fVSHLYLOyMr0C10Rn-Ri56vFz9yhERcfjhUNeW00qXbkuxi_Ad0d9qhcsVhFUY0F4tRIiAkEsvD_Uzp7hsOHh6sXW3acWxp5SlgSG7bQeIw-hpGK388jsI4tuo6r1P3ftG-DtYnKyxPipZKMEYSzUvJSqnCgR4R6uIRrZmSjuIal__G4X_grikZ7eGC-0pSlec5L8pLM540y4g3VNZUt7jtUFuRCvz2CH3_tNSR3jste_ku1VsWJ1_q4cNvOVOciJNp9dPfFHd3fV8Xkd1JfwNoDI7207nqygZqxpgV1G2oFdTQbo9Sbw-r6rRbzlpjqLb99q_QheSsQDNBvc2UsDugz6tOK22LrIczF1dC3JFbAFf3NFOfE_V1SVy5hQIS11N_M8R3iZuQN4VDpaTxgaSut0a5gJFbskwl0nx-nKQMkWdKj-e3v63Z_EA?type=png)](https://mermaid.live/edit#pako:eNq9Vm1v2jAQ_itRPoFE_0BUVcpCOtBYQQnbpC4TcpMDLBLbsx02VvW_z4kDOImBSZX2CXz33Otj3-XVTWkGruemORJijNGGoyIhjlOfnSDHQKTPWI5TJDElzmuldJzFPFp6DiZSH4PJl6dPq3j6HBrCx-ksXMXLeeR_DFcLfznxnFhyTDZaXSBMBohvxFH8_cew0rx1wweUEEjN6Gktj2m6A6ms61-t4SUZ9LxQssaboy0HIZdQsBxJGAw9JzLOHcNv8NK2RVmm4LTkKUwQyXLgYsBhg4Xkh9qTqYoaxfBkG1AuPiPGVK2mXSVugY0UfP6zxHt6TGCNc3hCBbQ7iZmfZaou0RYzyqVBR-Nq0PUx6tuPzrYXKZGc5qpKW1v7TT1RBnyPUwUIzKNGlCynKHtU2fVSHLYLOyMr0C10Rn-Ri56vFz9yhERcfjhUNeW00qXbkuxi_Ad0d9qhcsVhFUY0F4tRIiAkEsvD_Uzp7hsOHh6sXW3acWxp5SlgSG7bQeIw-hpGK388jsI4tuo6r1P3ftG-DtYnKyxPipZKMEYSzUvJSqnCgR4R6uIRrZmSjuIal__G4X_grikZ7eGC-0pSlec5L8pLM540y4g3VNZUt7jtUFuRCvz2CH3_tNSR3jste_ku1VsWJ1_q4cNvOVOciJNp9dPfFHd3fV8Xkd1JfwNoDI7207nqygZqxpgV1G2oFdTQbo9Sbw-r6rRbzlpjqLb99q_QheSsQDNBvc2UsDugz6tOK22LrIczF1dC3JFbAFf3NFOfE_V1SVy5hQIS11N_M8R3iZuQN4VDpaTxgaSut0a5gJFbskwl0nx-nKQMkWdKj-e3v63Z_EA)

```classDiagram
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
