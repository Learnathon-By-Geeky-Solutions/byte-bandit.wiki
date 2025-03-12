## Core Functional Requirements
The application must support the following core functionalities:

- **File Upload**: Users should be able to upload files from any device, with support for resumable uploads in case of interruptions.
- **File Download**: Users should be able to download files on any device, ensuring the correct file version is retrieved.
- **File Sharing**: Users should be able to share files with others and view files shared with them.
- **File Synchronization**: The system should allow automatic syncing of files across devices.

## User Access and Roles

### **User Roles**
- **Guest Users**: Can access and view publicly shared files. Functionality is limited to viewing and downloading publicly accessible content.
- **Registered Users**: Have full access to the application's features, including:
    - Personal file storage and management.
    - File uploading, downloading, and deletion.
    - File sharing with other users and publicly.
    - File synchronization across devices.

### **User Account Management**
- **Registration & Login**:
    - Users can create an account using their email and password, with email verification to activate the account.
    - Users can also sign up and log in using their Google account.
- **Authentication**:
    - The system supports secure password-based login.
    - The system supports login via Google account.
    - Users remain logged in across sessions for ease of access.
- **Authorization**:
    - Access to features and data is controlled based on user roles and permissions. Registered users have full access to their own files, while guest users have limited access.
    - The system ensures that users only access files they are authorized to view or manage.
## File Operations
- **Upload Files**: Supports large file uploads up to 4GB with resumable upload capability.
- **Download Files**: Ensures correct file version retrieval and supports bulk downloads as compressed archives (.zip).
- **Delete Files**:
  - Move files to the Trash folder for potential recovery.
  - Option for permanent deletion with confirmation.
- **Rename Files**: Allows renaming without disrupting metadata or shared links.
- **Move Files**: Drag-and-drop functionality and "Move To" dialog for file reorganization.
- **File Categorization**: Users can tag files for better organization.
- **File Previews**: Supported file types can be previewed within the system.

## Folder Operations
- **Create Folders**: Users can create folders to organize files.
- **Rename & Move Folders**: Users can rename and move folders with changes reflected in shared links.
- **Delete Folders**:
  - Option to retain files or permanently delete folder contents.
  - Confirmation prompt before deletion.
- **List Files & Folders**: Provides sorting, breadcrumb navigation, and search functionalities.

## File and Folder Sharing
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