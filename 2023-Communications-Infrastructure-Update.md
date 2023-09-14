This page is written in Markdown.

## Current System
Our current infrastructure consists of the following:

* pwg.org DNS domain
* HTTP Service
   * Dynamo for templates + Bootstrap for layout
      * Bootstrap layout supports responsive layout / responsive design
      * Dynamo templates reference the Bootstrap layout "elements" and server-side merges the template elements in before returning page content
   * Static pages
      * Members list
      * Meetings page
      * Homes for each Workgroup
         * Workgroup Info
         * Draft documents
         * Approved documents
      * Special topic pages
         * IPP Everywhere
         * 3D printing
   * Dynamo system (PHP + database + website user accounts) for dynamic content
      * Approved document errata reporting system
      * IPP Everywhere certification registry
      * Blog postings
      * Announcements
      * Other website "artifacts" - Articles, Documents, Organizations, Users, Workgroups, Issues, Self-certification Submissions
   * Mailing list archives
   * FTP file service read-only access via HTTP (URLs to this are used widely throughout PWG specifications for cross-reference)
* FTP Service
   * Read-only and read-write access to file repository
   * FTP used historically and "ftp:" scheme URIs are in many old 
* Email Service
   * Role based email addresses
      * chair@pwg.org
      * vice-chair@pwg.org
      * secretary@pwg.org
      * webmaster@pwg.org
      * etc.
* Mailing List Service
   * Mailing lists for all workgroups, plus some other special purpose mailing lists
   * Archives of earlier mailing list traffic
      * Hosted outside the static website and the dynamo dynamic site - config via Apache
* Git source code service
   * Hosted on GitHub and not reason to move this


## Requirements
* pwg.org domain
   * Registration
   * Subdomains?
* Public Website
   * Basic PWG organization information pages: About page, Officers, Meetings, Members & How to Join, Special Topics
      * Easy / easier to edit (HTML, Markdown, web-based tools)
         * WYSIWYG if possible?
         * Templating is awkward currently - cannot preview it before "posting" the updates
      * Portable
   * Workgroup homepages
      * About
      * Approved documents
      * Draft documents
      * References
   * Dynamic content system (also discussed below)
      * Errata reporting
      * Blog / announcements page
      * User accounts system
      * Document Management (standards and other PWG Documents) including errata reporting system
* FTP site
   * Legacy FTP URL document access 
* Email
   * Role-based email addresses for roles named in Roles & Responsibilities
      * Forwarding
      * Webmail
      * IMAP
   * Mailing lists
      * Subscribe / Unsubscribe with captcha
      * Archives access
         * HTTP/HTTPS
         * Mailing list requests? (may be bad...)
* Document management
   * User-based access control - we use a shared credential currently for the FTP site
   * Approved PWG Documents publication
      * Also via "public" HTTP URLs
      * Errata reporting system
      * Log?
      * Version history?
   * Draft PWG Document management
      * Document access
      * Commenting etc.
* Account Management
   * Single account for all services? Or separate accounts for each?
   * Member accounts vs. non-member accounts?
* Teleconferencing
   * Integration with above infrastructure?
* Other services / infrastructure we don't have currently
   * Instant messaging / chat
   * Calendar
   
## Solutions Options
* PWG Linode VM
   * Current System
   * Maintained by Mike
* ICDSoft
   * Web hosting provider
   * Smith has used them with other orgs for a while (> 10 years)
* GitHub Pages
   * With Git + Other Stuff
   * Host pages using GitHub's website hosting system
   * Other facilities may be needed to cover other communications requirements
      * FTP legacy file server access?
      * Email hosting?
      * Mailing list hosting?
      
## Requirements & Solutions Comparison

### Domain Registration

| Requirements - Domain Registration  | Current System                        | ICDSoft                     | GitHub Pages     |
|-------------------------------------|---------------------------------------|-----------------------------|------------------|
| pwg.org domain registration         | Network Solution >>> GoDaddy          | Integrated / subcontracted  | ???              |
| pwg.org subdomains                  | Network Solution >>> GoDaddy          | Integrated / subcontracted  | ???              |

### Website

| Requirements - Website                         | Current System                        | ICDSoft              | GitHub Pages        |
|------------------------------------------------|---------------------------------------|----------------------|---------------------|
| Static Web Pages - technology                  | HTML 4 with some format tricks (tabs) | Same as Current Site | ???                 |
| Static Web Pages - Edit method                 | Open source via FTP, Edit & re-upload | Same as Current Site | ???                 |
| Static Web Pages - easy to edit?               | Sort of?                              | Same as Current Site | ???                 |
| Static Web Pages - portable markup / source    | Yes                                   | Yes                  | ???                 |
| Workgroup homepages - technology               | HTML 4 with some format tricks (tabs) | Same as Current Site | ???                 |
| Workgroup homepages - Edit method              | Open source via FTP, Edit & re-upload | Same as Current Site | ???                 |
| Workgroup homepages - easy to edit?            | Sort of?                              | Same as Current Site | ???                 |
| Workgroup homepages - portable markup / source | Yes                                   | Yes                  | ???                 |
| Dynamic site capability (LAMP or LAMPish)      | Yes                                   | Yes                  | No?                 |
| Site accounts                                  | Yes - local                           | Yes -  Local         | Yes - GitHub account|

### FTP Site

| Requirements - FTP Site           | Current System | ICDSoft   | GitHub Pages |
|-----------------------------------|----------------|-----------|--------------|
| Anonymous FTP                     | Yes            | Yes       | ???          |
| Authenticated access [1]          | Yes            | Yes       | ???          |
| Local accounts (FTP only)         | Yes            | Yes       | ???          |
| FTPS (FTP over TLS) support [1]   | Yes            | ???       | ???          |

[1] If Document Management (requirements below) moves to something other than FTP, then this may not be needed

### Email

| Requirements - Email                          | Current System               | ICDSoft     | GitHub Pages  |
|-----------------------------------------------|------------------------------|-------------|---------------|
| Role email addresses for PWG officers         | Yes (private mailing lists)  | Yes         | ???           |
| Role email addresses for PWG staff & liaisons | Yes (private mailing lists)  | Yes         | ???           |
| Mail forwarding                               | Yes                          | Yes         | ???           |
| Webmail access                                | No                           | Yes         | ???           |
| IMAP / POP access                             | No                           | Yes         | ???           |


### Mailing Lists

| Requirements - Mailing Lists                 | Current System  | ICDSoft  | GitHub Pages  |
|----------------------------------------------|-----------------|----------|---------------|
| pwg-announce and other general lists         | Yes             | Yes      | ???           |
| Workgroup mailing lists                      | Yes             | Yes      | ???           |
| Special purpose lists (ippeveselfcert)       | Yes             | Yes      | ???           |
| List archives available via web              | Yes             | Yes      | ???           |


### Document Management

| Requirements - Document Management           | Current System            | ICDSoft               | GitHub Pages               |
|----------------------------------------------|---------------------------|-----------------------|----------------------------|
| Documents available to anyone                | Anonymous FTP, HTTP       | FTP, HTTP             | HTTP                       |
| Document revision control                    | PWG Namespace Policy      | PWG Namespace Policy  | git, PWG Namespace Policy  |
| Document errata reporting / bug reporting    | Yes (Dynamo)              | Yes (Dynamo)          | Yes (GitHub issue tracker) |


### Account Management

| Requirements - Account Management            | Current System                        | ICDSoft              | GitHub Pages     |
|----------------------------------------------|---------------------------------------|----------------------|------------------|
| Per-user accounts - website                  | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |
| Per-user accounts - FTP site                 | Not currently                         | Yes                  | No (no FTP)      |
| Per-user accounts - mailing lists            | Yes (Mailman)                         | Yes (Mailman)        | Yes (GitHub)     |
| Per-user accounts - website                  | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |
| Per-user accounts - website                  | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |
| Per-user accounts                            | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |
| Per-user accounts                            | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |
| Per-user accounts                            | Yes (Dynamo)                          | Yes (Dynamo)         | Yes (GitHub)     |


### Teleconferencing

| Requirements - Teleconferencing              | Current System                          | ICDSoft              | GitHub Pages     |
|----------------------------------------------|---------------------------------------|----------------------|------------------|
| Static Web Pages - easy to edit              |                                       |                      | ???              |




