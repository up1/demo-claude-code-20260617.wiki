## Workflow
```
Create service diagram of that in single diagram

Flow of message in in the inbox
1. user open web
2. get data from message-service
3. message-service get data from mongodb


Flow of messages from multiple channels that keep in mongodb
1. channels : Facebbok, LINE, Instagram, Twitter
2. Each channel send messages to rabitmq
3. message-service consume messages from rabitmq and save to mongodb
```


## Service diagram
```mermaid
graph TD
    subgraph Client Layer
        User["User Browser/Web App"]
    end

    subgraph External Channels
        FB["Facebook API"]
        LN["LINE API"]
        IG["Instagram API"]
        TW["Twitter API"]
    end

    subgraph Message Broker
        RMQ["RabbitMQ Message Queue"]
    end

    subgraph Application Services
        MS["Message-Service"]
    end

    subgraph Persistence Layer
        DB[("MongoDB Database")]
    end

    User -- "1. Open Web / Request Inbox" --> MS
    MS -- "2. Fetch Message History" --> DB
    DB -- "3. Return Data" --> MS
    MS -- "4. Display Messages" --> User

    FB -- "Send Webhook Message" --> RMQ
    LN -- "Send Webhook Message" --> RMQ
    IG -- "Send Webhook Message" --> RMQ
    TW -- "Send Webhook Message" --> RMQ

    RMQ -- "Async Message Delivery" --> MS
    MS -- "Process & Save" --> DB

    style User fill:#f9f,stroke:#333,stroke-width:2px
    style DB fill:#4db33d,stroke:#333,stroke-width:2px,color:#fff
    style RMQ fill:#ff6600,stroke:#333,stroke-width:2px,color:#fff
    style MS fill:#66ccff,stroke:#333,stroke-width:2px
    style FB fill:#1877f2,stroke:#333,color:#fff
    style LN fill:#00c300,stroke:#333,color:#fff
    style IG fill:#e1306c,stroke:#333,color:#fff
    style TW fill:#1da1f2,stroke:#333,color:#fff
```