# 🧩 OrganEase System Architecture — ER Diagram

```mermaid
erDiagram
    USERS {
        STRING _id PK "Primary Key"
        STRING name
        STRING email "Unique"
        STRING password
        NUMBER userRole
        NUMBER phoneNumber
        STRING userImage "default: user.png"
        BOOLEAN verified "default: false"
        STRING secretKey
        ARRAY history
        DATE createdAt
        DATE updatedAt
    }

    CATEGORIES {
        STRING _id PK "Primary Key"
        STRING cName
        STRING cDescription
        STRING cImage
        STRING cStatus
        DATE createdAt
        DATE updatedAt
    }

    PRODUCTS {
        STRING _id PK "Primary Key"
        NUMBER pName
        STRING pDescription
        NUMBER pPrice
        NUMBER pSold
        NUMBER pQuantity
        STRING pOffer
        ARRAY pImages
        STRING pStatus
        DATE createdAt
        DATE updatedAt
        OBJECTID pCategory FK "→ CATEGORIES._id"
    }

    ORDERS {
        STRING _id PK "Primary Key"
        ARRAY allProduct "→ PRODUCTS._id (with quantity)"
        OBJECTID user FK "→ USERS._id"
        NUMBER amount
        STRING transactionId
        STRING address
        NUMBER phone
        STRING status "enum: Not processed|Under Scrutiny|Request Accepted|Expired|Cancelled"
        DATE createdAt
        DATE updatedAt
    }

    CUSTOMIZES {
        STRING _id PK "Primary Key"
        STRING slideImage
        NUMBER firstShow "default: 0"
        DATE createdAt
        DATE updatedAt
    }

    %% Relationships
    USERS ||--o{ ORDERS : "places"
    ORDERS ||--|{ PRODUCTS : "contains"
    USERS ||--o{ PRODUCTS : "reviews"
    CATEGORIES ||--o{ PRODUCTS : "classifies"
