```
sequenceDiagram
Frontend->>Server: Procurar Arquivo
Frontend -->> Server: Descrição dos Arquivos
loop SuperServer
    Server->>Server: Sincronizar
    Server -->> Server: Descrição dos arquivos
end
Frontend->>ClientDaemon: Buscar Arquivo Parcial
Frontend -->> ClientDaemon: Arquivo Parcial
ClientDaemon ->> Server: Publicar Arquivos
```