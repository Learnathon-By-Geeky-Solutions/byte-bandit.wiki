# Functional Requirements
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

# Non-Functional Requirements

## Availability
- The system must maintain **99.9% uptime**, ensuring continuous access to file storage and sharing services.
- High availability should be prioritized over consistency, ensuring users can always upload, download, and share files without downtime.
- Failover mechanisms must be in place to maintain service availability in case of system failures.

## Scalability
- The system should be able to handle **simultaneous file uploads and downloads** from thousands of users without performance degradation.
- It must support **horizontal scaling**, allowing for increased capacity as user demand grows.
- Distributed architecture should be considered to manage load balancing effectively.

## Performance and Latency
- File operations (e.g., uploading, downloading, listing files, changing permissions) should have a response time of **under 200ms**.
- The system should **minimize upload, download, and synchronization delays**, ensuring fast and seamless file transfers.
- Caching mechanisms should be used to optimize frequently accessed metadata and file previews.

## Security
- Secure authentication methods, including **OAuth2, JWT-based session management, and Two-Factor Authentication (2FA)**, must be implemented.
- Authorization should follow **Role-Based Access Control (RBAC)**, ensuring users can only perform actions permitted by their roles.
- The system must **protect against CSRF, XSS, and SQL Injection attacks**.
- Future enhancement: Files should be **encrypted in transit (TLS 1.2/1.3) and at rest (AES-256 encryption)** to prevent unauthorized access.

## Large File Support
- The system should support uploading and downloading **files up to 4GB**, with plans to expand to larger sizes in the future.
- **Resumable uploads and downloads** must be supported to prevent data loss during interruptions.

## Logging and Monitoring
- Detailed logs of user actions (file uploads, downloads, permission changes) should be maintained for **audit purposes**.
- Rate limiting and throttling should be implemented to **prevent abuse and Distributed Denial-of-Service (DDoS) attacks**.

# Future Enhancements
## Data Integrity and Reliability
- The system must ensure **files remain unaltered and uncorrupted** during transfer through **checksum validation**.
- Mechanisms should be in place to detect **file corruption** and allow users to recover lost or damaged files.
- Automatic backups should be taken at regular intervals to enable **disaster recovery**.
## Compliance and Privacy
- The system should comply with data protection regulations such as **GDPR** and **local data privacy laws**.
- User data should be anonymized where necessary, and **data retention policies** must be clearly defined.
- Users must be able to **permanently delete their files and accounts**, with clear policies on data erasure.

