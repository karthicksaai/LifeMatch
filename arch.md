# 🧩 LifeMatch ER Diagram

```mermaid
erDiagram
    users {
        string id PK
        string name
        string email
        string password
        int userRole
        int phoneNumber
        string userImage
        boolean verified
        string secretKey
        string history
        date createdAt
        date updatedAt
    }

    categories {
        string id PK
        string cName
        string cDescription
        string cImage
        string cStatus
        date createdAt
        date updatedAt
    }

    products {
        string id PK
        string pName
        string pDescription
        int pPrice
        int pSold
        int pQuantity
        string pOffer
        string pImages
        string pStatus
        date createdAt
        date updatedAt
        string pCategory FK
    }

    orders {
        string id PK
        string allProduct
        string user FK
        int amount
        string transactionId
        string address
        int phone
        string status
        date createdAt
        date updatedAt
    }

    customizes {
        string id PK
        string slideImage
        int firstShow
        date createdAt
        date updatedAt
    }

    users ||--o{ orders : places
    orders ||--|{ products : contains
    users ||--o{ products : reviews
    categories ||--o{ products : classifies
