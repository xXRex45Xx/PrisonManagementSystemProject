# Prison Management System Project

A comprehensive Windows desktop application for managing prison operations, including prisoner records, visitor management, cell assignments, staff scheduling, treatment programs, and case files. Built with C#, .NET Framework, and SQL Server as a term project for Windows Programming course.

## Features

### Core Modules

#### Prisoner Management
- **Prisoner Registration**: Add new inmates with personal details, crime information, sentencing data
- **Inmate Records**: Maintain prisoner profiles, photos, fingerprints, medical history
- **Release Processing**: Generate release documents and certificates
- **Search & Filter**: Find prisoners by ID, name, cell location, status

#### Cell Management
- **Cell Assignment**: Assign prisoners to specific cells based on security level
- **Capacity Tracking**: Monitor cell occupancy and availability
- **Block Management**: Organize cells into prison blocks/wards
- **Transfer Handling**: Move prisoners between cells or blocks

#### Guard & Staff Management
- **Guard Information**: Register and manage correctional officers
- **Shift Scheduling**: Assign guards to different shifts and zones
- **Access Control**: Track guard access permissions
- **Staff Directory**: View all prison personnel

#### Visitor Management
- **Visitor Registration**: Log visitor information (family, legal representatives)
- **Visit Scheduling**: Book visitation appointments
- **Search Visitors**: Find visitors by prisoner association
- **View All Visitors**: Complete visitor database
- **Select Visitor**: Quick visitor lookup for check-in

#### Medical & Treatment Services
- **Doctor Information**: Manage prison medical staff records
- **Treatment Programs**: Track therapy and rehabilitation programs
- **Medical Records**: Maintain prisoner health information
- **Appointment Scheduling**: Schedule doctor visits

#### Case Management
- **Case Files**: Store legal case documentation
- **Case Tracking**: Monitor case progress and status
- **Court Dates**: Schedule and track court appearances
- **Legal Documents**: Attach case-related files

#### Reception & Intake
- **Admission Processing**: Handle new prisoner intake procedures
- **Initial Assessment**: Record arrest details, security classification
- **Documentation**: Generate admission paperwork
- **Booking Photos**: Capture mugshots and records

## Tech Stack

### Development Framework
- **C#** - Primary programming language
- **.NET Framework** - Windows application framework
- **Windows Forms (WinForms)** - Desktop UI toolkit
- **Entity Framework / ADO.NET** - Database access layer

### Database
- **Microsoft SQL Server** - Relational database
- **SQL Query Scripts** - Database schema and data queries

### Architecture
- **MVC-like Pattern**: Separation of Presentation Layer and Data Access Layer
- **Layered Architecture**:
  - **PresentationLayer**: Windows Forms UI (designer files, form logic)
  - **DataAccessLayer**: Database operations and queries
  - **BusinessLogicLayer**: Application business rules

### Project Structure Overview
```
PrisonManagementSystemProjectv0/
├── Data Access Layer/
│   └── PrisonDataDBLayer/
│       ├── VisitDBLayer.cs          # Visitation management
│       ├── PrisonCellDBLayer.cs     # Cell assignments
│       ├── PrisonerDBLayer.cs       # Inmate database operations
│       ├── GuardInfoDBLayer.cs      # Staff information
│       ├── TreatmentDBLayer.cs      # Treatment programs
│       ├── VisitorDBLayer.cs        # Visitor records
│       ├── PrisonBlockDBLayer.cs    # Block management
│       ├── CaseDBLayer.cs           # Case file handling
│       ├── DoctorInfoDBLayer.cs     # Medical staff data
│       ├── ReceptionInfoDBLayer.cs  # Intake processing
│       └── UserDBLayer.cs           # User authentication
├── PresentationLayer/
│   ├── OldLoginForm.Designer.cs     # Login UI (legacy)
│   ├── Administrator/
│   │   └── VisitorForms/
│   │       ├── SearchVisitorForm.Designer.cs
│   │       ├── ViewAllVisitorForm.cs
│   │       └── SelectVisitorForm.Designer.cs
│   └── [Other UI Forms]
├── SQL Query/
│   └── PrisonDatabaseSQLQuery.sql   # Database scripts
├── PMS Setup/
│   └── PMS Setup.vdproj             # Deployment project
└── README.md                        # This documentation
```

## Installation

### Prerequisites
- Windows 10 or later (Windows 11 recommended)
- .NET Framework 4.7.2 or higher
- Microsoft SQL Server Express (free edition) or full SQL Server
- Visual Studio 2019/2022 (for development and deployment)
- Git (optional, for cloning)

### Database Setup

1. **Create SQL Server Instance:**
   - Install SQL Server Express or use existing instance
   - Ensure SQL Server Service is running

2. **Create Database:**
   ```sql
   -- Execute this in SQL Server Management Studio
   CREATE DATABASE PrisonManagementDB;
   GO
   
   USE PrisonManagementDB;
   GO
   
   -- Run the provided SQL query file to create tables
   -- Execute: PrisonDatabaseSQLQuery.sql
   ```

3. **Configure Connection String:**
   Update the connection string in the application's `App.config` or code:
   ```xml
   <connectionStrings>
     <add name="PrisonDB" 
          connectionString="Data Source=YOUR_SERVER;Initial Catalog=PrisonManagementDB;Integrated Security=True;" 
          providerName="System.Data.SqlClient"/>
   </connectionStrings>
   ```

### Application Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/xXRex45Xx/PrisonManagementSystemProject.git
   cd PrisonManagementSystemProject
   ```

2. **Open in Visual Studio:**
   - Open `PrisonManagementSystemProjectv0.sln` solution file
   - Restore NuGet packages if prompted

3. **Build the solution:**
   - Press `Ctrl+Shift+B` or go to Build → Build Solution
   - Ensure no errors are reported

4. **Configure database connection:**
   - Update connection string as needed
   - Test database connection

5. **Run the application:**
   - Press `F5` or click Run (green play button)
   - Application will launch with login screen

## Usage Guide

### Getting Started

1. **Login:**
   - Launch the application
   - Enter username and password
   - Click "Login" to access system

2. **Dashboard:**
   - View prison statistics overview
   - Access quick actions and navigation menu

### Module Navigation

#### Prisoner Management
- Navigate to "Prisoner Management" menu
- Use "Add New Prisoner" for registration
- Search existing prisoners by ID or name
- View prisoner details, cell assignment, treatment history

#### Cell Assignment
- Go to "Cell Management" section
- View current block and cell occupancy
- Assign prisoners to available cells
- Process transfers between locations

#### Visitor Management
- Access "Visitor Management" from main menu
- Search for visitors by prisoner association
- Add new visitor records
- Schedule and manage visitation appointments

#### Treatment Programs
- Navigate to medical/treatment section
- View assigned treatment programs
- Track prisoner progress in rehabilitation
- Generate treatment reports

### User Roles

1. **Administrator:** Full system access, user management, reports
2. **Receptionist:** Intake processing, initial prisoner registration
3. **Security Officer:** Cell assignments, guard supervision
4. **Medical Staff:** Treatment programs, medical records access
5. **Visitor Services:** Visitor management, appointment scheduling

## Database Schema Overview

### Main Tables

**Prisoner Management:**
- `prisoners` - Inmate records (personal info, sentence details)
- `prisoner_photos` - Mugshots and identification images
- `medical_records` - Health information

**Facility Management:**
- `prison_blocks` - Block/ward definitions
- `cells` - Individual cell records with capacity
- `cell_assignments` - Current prisoner-cell relationships
- `transfers` - Movement history between locations

**Personnel:**
- `guards` - Correctional officer information
- `doctors` - Medical staff profiles
- `receptionists` - Intake staff records
- `users` - System login accounts

**Visitation:**
- `visitors` - Visitor database (family, legal)
- `visits` - Scheduled visitation appointments
- `visit_logs` - Check-in/check-out tracking

**Cases & Treatment:**
- `cases` - Legal case documentation
- `treatments` - Rehabilitation programs
- `case_dates` - Court appearance scheduling

## Deployment

### Creating Setup Package

1. **Open Deployment Project:**
   - Open `PMS Setup.vdproj` in Visual Studio
   - Configure installation package settings

2. **Build Deployment Project:**
   - Right-click project → Build
   - Setup files generated in `bin/Release/` folder

3. **Distribute Installer:**
   - Share `.msi` or `.exe` installer file
   - Include database setup instructions

## Configuration

### App.config Settings

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <connectionStrings>
    <!-- Update with your server details -->
    <add name="PrisonDB" 
         connectionString="Data Source=.;Initial Catalog=PrisonManagementDB;Integrated Security=True;" 
         providerName="System.Data.SqlClient"/>
  </connectionStrings>
  <appSettings>
    <add key="MaxVisitorsPerDay" value="5"/>
    <add key="SessionTimeoutMinutes" value="30"/>
  </appSettings>
</configuration>
```

## Security Features

- **Authentication**: Username/password login with hashed passwords
- **Role-based Access Control**: Different permission levels for users
- **Audit Trail**: Track user actions and system changes
- **Data Validation**: Input validation on all forms
- **Secure Connections**: Encrypted database connections (optional)

## Troubleshooting

### Common Issues

1. **Cannot Connect to Database**
   - Verify SQL Server is running: Services → SQL Server (MSSQLSERVER)
   - Check connection string in configuration file
   - Ensure database exists and user has permissions

2. **Login Fails**
   - Verify user account exists in database
   - Check password hashing algorithm matches
   - Reset admin credentials if locked out

3. **Form Not Loading Properly**
   - Check .NET Framework version compatibility
   - Rebuild solution from scratch
   - Check for missing form dependencies

4. **Performance Issues**
   - Optimize SQL queries in DBLayer files
   - Add database indexes for frequently searched fields
   - Consider pagination for large datasets

## Development Notes

### Code Structure
- Each DBLayer.cs handles one entity's database operations
- Follows repository pattern for data access
- Uses ADO.NET directly (or Entity Framework if configured)

### UI Design
- Windows Forms Designer files (.Designer.cs) auto-generated
- Form logic in separate .cs files
- Consistent styling across forms

### Best Practices
- Never store plain text passwords
- Validate all user inputs
- Handle exceptions gracefully
- Log important operations
- Backup database regularly

## Known Issues & Limitations

- **UI Modernization**: Some forms may appear dated (WinForms design)
- **Mobile Access**: Desktop-only application, no mobile version
- **Concurrent Users**: Unoptimized for very large installations
- **Cloud Deployment**: Designed for on-premise SQL Server
- **Language Support**: Currently English only

## Contributing

1. Fork the repository
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Make changes and test thoroughly
4. Commit with clear messages
5. Push to branch
6. Open Pull Request

## License

This project is developed as part of academic coursework for Windows Programming. All rights reserved.

---

**Academic Disclaimer**: This application was created as a term project demonstrating principles of database-driven Windows applications. For production use, additional security hardening, comprehensive testing, and performance optimization would be required. The system should not be used for actual prison management without significant development and validation by qualified professionals.

## Additional Resources

- **SQL Query File**: `PrisonDatabaseSQLQuery.sql` contains all table definitions
- **Setup Instructions**: See PMS Setup folder for deployment configuration
- **Code Documentation**: Comments within C# source files explain business logic
