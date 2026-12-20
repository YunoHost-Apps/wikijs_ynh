# Upgrade from 2.x
:warning: **READ CAREFULLY**  

Please take the time to fully read this section before upgrading. There are multiple major differences between the two versions to take into consideration first.

## Migration Process

Because of the major differences between 2.x and 3.x, an in-place upgrade is NOT possible. Instead, a migration process is provided to easily transfer all data between your old 2.x installation and a new 3.x installation.

### 1- Create a .wkbackup migration package  
- Upgrade your current Wiki.js 2.x installation to the latest 2.x version (2.5.317).
- Under Administration Area Utilities, click the Export for Wiki.js 3.x tool.
- Leave all checkboxes checked and click the Create Package button.
- Download the package upon completion.

### 2- Install Wiki.js 3.x  
- Install a new Wiki.js 3.x instance.
- Login using the root administrator account.
- On the welcome screen, click the Administration Area button.
- Go to Utilities and click Proceed next to the Import from Wiki.js 2.x utility.

### 3- Import the migration package  
- Leave all options to their defaults, and browse to your .wkbackup file you downloaded earlier by clicking the Select archive... button.
- Click the Start Import button to begin the import.
- Follow the progress on the right. Look out for any error.
- Review site settings and system configuration to ensure everything matches your expectations.

:warning: **Important**  

Some settings are deliberatly NOT imported:

- Module settings (like storage, authentication, comments, analytics, etc.) to avoid unwanted conflicts with your old Wiki.js 2.x installation.
- Security and mail settings because of potential differences in behavior.
- Site logo and login background, as it's uploaded rather than linked externally in 3.x.
- Site hostname to avoid locking you out of your new installation by pointing to the 2.x installation hostname.

:warning: **Important**  

Imported users will not be linked to any authentication strategies. This is normal. Users are no longer locked to only a single authentication strategy in 3.x. They will automatically be linked again on first login by email address matching.

✔️ **Tip**

The import is idempotent and can safely be performed multiple times. Existing items will be skipped unless the Overwrite on conflict option is checked.

