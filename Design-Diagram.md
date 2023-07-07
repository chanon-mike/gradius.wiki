## ER Diagram

```mermaid
erDiagram 
    Game {
        int id PK
        string status "WAITING | PLAYING | ENDING"
        string[] playerId FK
    }
    Player {
        string userId PK
        number life
        number score 
        number[] powerupId FK
    }
    Bullet {
        int id PK
        int categoryId FK "MISSILE | DOUBLE | LASER"
    }
    Powerup {
        int id PK
        int categoryId FK
    }
    PowerupCategory {
        int id PK
        string type "SPEED UP | MISSILE | DOUBLE | LASER | OPTION | SHIELD"
    }
    Enemy {
        int id PK
        int health
        int score
    }

    Game ||--|{ Player : "contains"
    Player ||--o{ Bullet: "can shoot"
    Player ||--o{ Powerup : "has"
    Powerup ||--|| PowerupCategory: "in"
    Bullet ||--|| PowerupCategory: "in"
```
