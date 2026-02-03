# Super Admin Portal - School Accounting System

A dedicated super administrator portal for the school accounting system with comprehensive management capabilities.

## 🔐 Features

### System Overview
- Real-time system statistics dashboard
- Student, admin, and revenue analytics
- Outstanding payments tracking
- Class breakdown visualization

### Administrator Management
- Create, edit, and delete admin accounts
- Password management for all administrators
- Role-based permission assignment
- View admin credentials and details

### Term Management
- Academic term creation and management
- Term status tracking (active, inactive, completed)
- Academic year organization

### Fee Management
- Individual fee creation and management
- Fee editing (name and amount)
- Fee categorization and organization
- Term and class-based fee structures

### System Settings
- School information management
- Currency settings
- System configuration options

### Audit & Security
- System audit logs
- Backup and restore functionality
- Enhanced security features
- Session management

## 🚀 Getting Started

### Prerequisites
- Web browser (Chrome, Firefox, Safari, Edge)
- Google Account for backend functionality
- Google Apps Script project

### Setup Instructions

1. **Set up Google Apps Script Backend**
   - Go to [Google Apps Script](https://script.google.com)
   - Create a new project
   - Copy the code from `new.gs` into the script editor
   - Update the `SPREADSHEET_ID` with your Google Sheet ID
   - Deploy as a web app

2. **Configure the Frontend**
   - Update the `scriptURL` in `super-admin.html`
   - Replace with your deployed Google Apps Script URL

3. **Create Google Spreadsheet**
   - Create a new Google Spreadsheet
   - The system will automatically create required sheets on first use

## 🔐 Default Login Credentials

- **Email**: admin@school.com
- **Password**: admin123
- **Role**: Super Admin

Alternative credentials:
- **Email**: superadmin@school.com
- **Password**: superadmin123

## 📁 Files

- `super-admin.html` - Super Admin Portal interface
- `new.gs` - Google Apps Script backend
- `README.md` - This documentation

## 🛠️ Usage

1. Open `super-admin.html` in your web browser
2. Login with super admin credentials
3. Access all system management features:
   - View system statistics
   - Manage administrators and passwords
   - Create and manage academic terms
   - Add and edit fees
   - Configure system settings
   - View audit logs and create backups

## 🔧 Configuration

### Backend Configuration
1. Update `SPREADSHEET_ID` in `new.gs` with your Google Sheet ID
2. Deploy Google Apps Script as web app
3. Update `scriptURL` in `super-admin.html` with your deployment URL

### Frontend Customization
- Modify school information in system settings
- Customize fee categories as needed
- Update role permissions if required

## 📊 Database Structure

The system uses Google Sheets with these sheets:
- **Students**: Student information and profiles
- **Admins**: Administrator accounts with passwords and roles
- **Terms**: Academic terms and periods
- **IndividualFees**: Individual fee items
- **Payments**: Payment records and transactions

## 🔒 Security Features

- Role-based access control
- Password management for all admins
- Session tracking and management
- Audit trail for all actions
- Secure authentication system

## 🆘 Support

For support:
1. Check Google Apps Script execution logs
2. Verify spreadsheet permissions and structure
3. Ensure proper deployment of the web app

## 📈 Version History

- **v1.0.0** - Initial super admin portal
- **v1.1.0** - Added password management
- **v1.2.0** - Enhanced fee management
- **v1.3.0** - Real-time system statistics
- **v1.4.0** - Improved security and audit features

---

**Super Admin Portal - Developed by BerachahGlobalConcept** 🚀