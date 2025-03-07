# Functional Requirements
### Core Functional Requirements
The application must support the following core functionalities:

- **File Upload**: Users should be able to upload files from any device, with support for resumable uploads in case of interruptions.
- **File Download**: Users should be able to download files on any device, ensuring the correct file version is retrieved.
- **File Sharing**: Users should be able to share files with others and view files shared with them.
- **File Synchronization**: The system should allow automatic syncing of files across devices.

### User Management

#### **User Roles**
- **Guest Users**: Limited access to publicly shared files.
- **Registered Users**: Full access to personal file storage, management, and sharing features.

#### **User Lifecycle**
- **Registration & Login**:
  - Signup via email and password with email verification.
  - Google-based signup using OAuth2 authentication.
- **Authentication**:
  - Password-based login with secure hashing (e.g., bcrypt).
  - Google login via OAuth2.
  - JWT issuance for session management.
- **Authorization**:
  - Role-Based Access Control (RBAC) defining permissions for different actions.
  - Secure token management, including refresh tokens and session security measures (e.g., HTTP-only cookies, CSRF protection).

### User Profile Management
- **Personal Information Management**: Users can update their name, profile picture, and email.
- **Security Features**:
  - Password reset via email verification.
  - Enforced password policies.
  - Optional Two-Factor Authentication (2FA).
- **Account Deactivation**: Users can deactivate their account, with data retention for 30 days before permanent deletion.

### File Operations
- **Upload Files**: Supports large file uploads up to 4GB with resumable upload capability.
- **Download Files**: Ensures correct file version retrieval and supports bulk downloads as compressed archives (.zip).
- **Delete Files**:
  - Move files to the Trash folder for potential recovery.
  - Option for permanent deletion with confirmation.
- **Rename Files**: Allows renaming without disrupting metadata or shared links.
- **Move Files**: Drag-and-drop functionality and "Move To" dialog for file reorganization.
- **File Categorization**: Users can tag files for better organization.
- **File Previews**: Supported file types can be previewed within the system.

### Folder Operations
- **Create Folders**: Users can create folders to organize files.
- **Rename & Move Folders**: Users can rename and move folders with changes reflected in shared links.
- **Delete Folders**:
  - Option to retain files or permanently delete folder contents.
  - Confirmation prompt before deletion.
- **List Files & Folders**: Provides sorting, breadcrumb navigation, and search functionalities.

### File and Folder Sharing
- **Direct Sharing**: Users can add specific email addresses with defined access levels:
  - **Viewer**: Read-only access.
  - **Editor**: Modify and manage access.
  - **Commentator**: Add comments but cannot edit.
  - **Owner**: Full control, including sharing permissions.
- **Shareable Links**:
  - Customizable access levels (View, Edit, Comment).
  - Optional password protection and expiration dates.
  - Access tracking logs (who accessed and what actions were performed).
- **Additional Controls**:
  - Restrict download for view-only files.
  - Ability to stop sharing at any time.
  - Ownership transfer to another user.

