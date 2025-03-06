## Overview
## Database Design
### ER Diagram
![image](https://github.com/user-attachments/assets/0947917e-d0eb-4a2f-bd14-61336012867c)
### User Table Schema  

The `User` table stores information about each registered user in the system. Below is a breakdown of each column and its purpose.  
#### Table Structure
| Column         | Type          | Description |
|---------------|--------------|-------------|
| **id** (PK)   | UUID / INT    | The primary key, a unique identifier for each user. Typically an auto-incremented integer or a UUID. |
| **name**      | VARCHAR       | The full name of the user. Can be nullable if optional. |
| **email**     | VARCHAR (UNIQUE) | The user's email address. Should be unique to prevent duplicate accounts. |
| **password_hash** | TEXT     | A hashed version of the user's password for security. Never stores plain text passwords. |
| **avatar_url** | TEXT / VARCHAR | The URL to the user's profile picture. Can be an external link or stored on the system. |
| **verified**  | BOOLEAN       | A flag (`true/false` or `1/0`) indicating whether the user's email is verified. |
| **created_at** | TIMESTAMP    | A timestamp indicating when the user was created. Useful for tracking sign-ups. |
| **updated_at** | TIMESTAMP    | A timestamp indicating the last time the user information was updated. Helps track modifications. |

#### Additional Considerations  

- **Indexes**: The `email` column should have a unique index to prevent duplicate accounts.  
- **Security**: Passwords should be stored using strong hashing algorithms like **bcrypt**.  
- **Timestamps**: `created_at` and `updated_at` should be automatically managed using `CURRENT_TIMESTAMP` on insert/update.  
- **Default Values**: `verified` can default to `false` to indicate unverified users upon registration.  

