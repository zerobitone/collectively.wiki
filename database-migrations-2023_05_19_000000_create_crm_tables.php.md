`database/migrations/2023_05_19_000000_create_crm_tables.php`

# CRM Tables Migration
# Create CRM Tables

This migration file creates the necessary database tables for a CRM (Customer Relationship Management) system using Laravel.

## Migration Details

### Customers Table

- Columns:
  - `id`: Integer (Primary key)
  - `firstname`: String
  - `lastname`: String
  - `email`: String (Unique)
  - `phone`: String
  - `address`: String
  - `city`: String
  - `state`: String
  - `country`: String
  - `postal_code`: String
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Contacts Table

- Columns:
  - `id`: Integer (Primary key)
  - `first_name`: String
  - `last_name`: String
  - `email`: String
  - `phone`: String
  - `customer_id`: Integer (Foreign key referencing `customers.id`)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Organizations Table

- Columns:
  - `id`: Integer (Primary key)
  - `name`: String
  - `industry`: String
  - `address`: String
  - `city`: String
  - `state`: String
  - `country`: String
  - `postal_code`: String
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Opportunities Table

- Columns:
  - `id`: Integer (Primary key)
  - `name`: String
  - `amount`: Decimal (8, 2)
  - `stage`: String
  - `customer_id`: Integer (Foreign key referencing `customers.id`)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Activities Table

- Columns:
  - `id`: Integer (Primary key)
  - `subject`: String
  - `due_date`: Date
  - `completed`: Boolean (Default: false)
  - `customer_id`: Integer (Foreign key referencing `customers.id`)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Authors Table

- Columns:
  - `id`: Integer (Primary key)
  - `name`: String
  - `email`: String (Unique)
  - `rating`: Decimal (4, 2) (Default: 0)
  - `level`: String (Default: 'Beginner')
  - `experience`: Integer (Default: 0)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### AuthorRatings Table

- Columns:
  - `id`: Integer (Primary key)
  - `author_id`: Integer (Foreign key referencing `authors.id`)
  - `customer_id`: Integer (Foreign key referencing `customers.id`)
  - `rating`: Integer
  - `comment`: Text (Nullable)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Notes Table

- Columns:
  - `id`: Integer (Primary key)
  - `content`: Text
  - `author_id`: Integer (Foreign key referencing `authors.id`)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Users Table

- Columns:
  - `id`: Integer (Primary key)
  - `name`: String
  - `email`: String (Unique)
  - `password`: String
  - `remember_token`: String
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Roles Table

- Columns:
  - `id`: Integer (Primary key)
  - `name`: String
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

### Role_User Pivot Table

- Columns:
  - `id`: Integer (Primary key)
  - `user_id`: Integer (Foreign key referencing `users.id`)
  - `role_id`: Integer (Foreign key referencing `roles.id`)
  - `created_at`: Timestamp
  - `updated_at`: Timestamp

## Migration Rollback

To rollback this migration and delete the created tables, run the following command:

```shell
php artisan migrate:rollback
