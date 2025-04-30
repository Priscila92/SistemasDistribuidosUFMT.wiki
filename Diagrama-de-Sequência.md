``` mermaid
sequenceDiagram
Frontend->>Server: Procurar Arquivo
Server -->> Frontend: Descrição dos Arquivos
loop SuperServer
    Server->>Server: Sincronizar
    Server -->> Server: Descrição dos arquivos
end
Frontend->>ClientDaemon: Buscar Arquivo Parcial
ClientDaemon -->> Frontend: Arquivo Parcial
ClientDaemon ->> Server: Publicar Arquivos
```



```
sequenceDiagram
Frontend->>Server: Procurar Arquivo
Server -->> Frontend: Descrição dos Arquivos
loop SuperServer
    Server->>Server: Sincronizar
    Server -->> Server: Descrição dos arquivos
end
Frontend->>ClientDaemon: Buscar Arquivo Parcial
ClientDaemon -->> Frontend: Arquivo Parcial
ClientDaemon ->> Server: Publicar Arquivos
```