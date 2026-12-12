# Gestión inteligente de tráfico con semáforos distribuidos

Proyecto de **Introducción a Sistemas Distribuidos** (2026-10): simulación de una ciudad con sensores de tráfico, análisis de congestión y control de semáforos repartido en tres computadores que se comunican con **ZeroMQ** y guardan los eventos en **MongoDB**, con réplica de respaldo y mensajes cifrados con AES.

```mermaid
flowchart LR
    subgraph PC1[PC1 · Adquisición de datos]
        S[Sensores<br/>cámara, espira, GPS] --> B[PublisherSensores<br/>secuencial o multihilo]
    end
    subgraph PC2[PC2 · Procesamiento y control]
        A[SubscriberAnalitica<br/>reglas de tráfico y semáforos]
        DB2[(MongoDB réplica<br/>DBHandler)]
        SY[SincronizadorBD]
    end
    subgraph PC3[PC3 · Monitoreo y persistencia]
        DB3[(MongoDB principal<br/>ServidorBDPrincipal)]
        C[ConsolaMonitoreo]
    end
    B -->|PUB/SUB :5555| A
    A -->|PUSH :5556| DB2
    A -->|PUSH :5558| DB3
    SY -->|recuperación :5558| DB3
    C -->|REQ/REP :5557<br/>ola verde y estado| A
    C -->|REQ/REP :5559<br/>consultas históricas| DB3
```

## Componentes

| Equipo | Clase | Función |
|--------|-------|---------|
| PC1 | `sensores/PublisherSensores`, `Sensor*`, `FabricaSensores` | Generan eventos de cámara, espira inductiva y GPS por intersección y los publican cifrados (modo secuencial o multihilo, dos escenarios de carga). |
| PC1 | `broker/BrokerZMQ`, `broker/GeneradorSensores` | Variante de la primera entrega con un broker intermedio. |
| PC2 | `analitica/SubscriberAnalitica`, `AnalizadorEventos` | Detecta tráfico normal, congestión y prioridades (ola verde) y cambia los semáforos. |
| PC2 | `analitica/DBHandler`, `SincronizadorBD` | Réplica local en MongoDB y reenvío de datos al servidor principal cuando se recupera. |
| PC3 | `monitoreo/ServidorBDPrincipal` | Persistencia principal y respuesta a consultas. |
| PC3 | `monitoreo/ConsolaMonitoreo` | Consola con autenticación para consultar historial, estado de intersecciones y forzar una ola verde. |
| Todos | `CryptoUtils` | Cifrado simétrico AES de los mensajes. |

## Requisitos

- Java 17 o superior
- MongoDB en PC2 y PC3 (`mongodb://localhost:27017`)
- Las librerías de `libs/`: JeroMQ 0.5.3 y MongoDB Java Driver 4.11.1

Las direcciones IP de PC1, PC2 y PC3 se configuran como constantes en `SubscriberAnalitica`, `SincronizadorBD` y `ConsolaMonitoreo`.

## Cómo compilar y ejecutar

Desde `Proyecto_Primera_Entrega_Distribuidos/` (en Windows reemplaza `:` por `;` en el classpath):

```bash
javac -cp "libs/*" -d bin PC1/sensores/*.java
javac -cp "libs/*" -d bin PC2/analitica/*.java
javac -cp "libs/*" -d bin PC3/monitoreo/*.java
```

Orden de arranque:

```bash
# PC3
java -cp "bin:libs/*" monitoreo.ServidorBDPrincipal
# PC2
java -cp "bin:libs/*" analitica.SubscriberAnalitica
# PC1: modo (secuencial | multihilo) y escenario de carga (1 | 2)
java -cp "bin:libs/*" sensores.PublisherSensores multihilo 1
# PC3, consola de consultas
java -cp "bin:libs/*" monitoreo.ConsolaMonitoreo
```

## Documentación

- [Entrega 1: modelos, diseño y protocolo de pruebas](docs/entrega-1-proyecto-distribuidos.pdf)

## Integrantes

David Santiago Calderón Idárraga y Santiago Ibañez Niño — Profesor: Rafael Páez Méndez, Pontificia Universidad Javeriana.
