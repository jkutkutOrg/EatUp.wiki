```mermaid
erDiagram
    product {
        id id
        str name
        str description
        img_id icon
        float price
    }

    allergy {
        id id
        str name
        img_id icon
    }

    product-allergy {
        id product
        id allergy
    }

    product ||--o{ product-allergy : contains
    product-allergy }o--|| allergy: present_in

    product-category {
        id product
        id category
    }

    product ||--|| product-category : categorized

    category {
        id category
        str name
    }

    product-category }o--|| category: categorized

    orders {
        id id
        id session
    }

    orders-product {
        id orders
        id product
        int quantity
    }

    session {
        id id
        id table_id
        boolean in_progress
    }

    orders-product }|--|| orders : generate
    product ||--|{ orders-product : is_ordered
    session ||--o{ orders: registers
```