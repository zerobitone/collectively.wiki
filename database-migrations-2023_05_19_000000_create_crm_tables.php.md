`database/migrations/2023_05_19_000000_create_crm_tables.php`

# CRM Tables Migration

This migration file creates the necessary database tables for the CRM module of your Laravel application.

## Customers Table

- `id` (Primary Key): Unique identifier for the customer.
- `name`: Name of the customer.
- `email`: Email address of the customer.
- `phone`: Phone number of the customer.
- `address`: Address of the customer.
- `city`: City of the customer.
- `state`: State of the customer.
- `country`: Country of the customer.
- `postal_code`: Postal code of the customer.

## Contacts Table

- `id` (Primary Key): Unique identifier for the contact.
- `first_name`: First name of the contact.
- `last_name`: Last name of the contact.
- `email`: Email address of the contact.
- `phone`: Phone number of the contact.
- `customer_id` (Foreign Key): References the `id` column of the `customers` table.

## Organizations Table

- `id` (Primary Key): Unique identifier for the organization.
- `name`: Name of the organization.
- `industry`: Industry of the organization.
- `address`: Address of the organization.
- `city`: City of the organization.
- `state`: State of the organization.
- `country`: Country of the organization.
- `postal_code`: Postal code of the organization.

## Opportunities Table

- `id` (Primary Key): Unique identifier for the opportunity.
- `name`: Name of the opportunity.
- `amount`: Amount of the opportunity.
- `stage`: Stage of the opportunity.
- `customer_id` (Foreign Key): References the `id` column of the `customers` table.

## Activities Table

- `id` (Primary Key): Unique identifier for the activity.
- `subject`: Subject of the activity.
- `due_date`: Due date of the activity.
- `completed`: Indicates whether the activity is completed or not.
- `customer_id` (Foreign Key): References the `id` column of the `customers` table.

## Notes Table

- `id` (Primary Key): Unique identifier for the note.
- `customer_id` (Foreign Key): References the `id` column of the `customers` table.
- `activity_id` (Foreign Key): References the `id` column of the `activities` table.
- `title`: Title of the note.
- `content`: Content of the note.
- `highlighted_text`: Highlighted text within the note (optional).
- `color`: Color selection for the note (optional).
- `comments`: Comments related to the note (optional).

## Users Table

- `id` (Primary Key): Unique identifier for the user.
- `name`: Name of the user.
- `email`: Email address of the user.
- `password`: Password of the user.
- `remember_token`: Remember token for the user.

## Roles Table

- `id` (Primary Key): Unique identifier for the role.
- `name`: Name of the role.

## Role_User Pivot Table

- `id` (Primary Key): Unique identifier for the pivot table.
- `user_id` (Foreign Key): References the `id` column of the `users` table.
- `role_id` (Foreign Key): References the `id` column of the `roles` table.

**Note:** The pivot table `role_user` establishes a many-to-many relationship between users and roles.

Please ensure to run the migration to create these CRM tables in your database before using the CRM module of your Laravel application.







