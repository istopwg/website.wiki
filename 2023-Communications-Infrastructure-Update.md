This page is written in Markdown.

## Current System
Our current infrastructure consists of the following:

* HTTP Service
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
* Git source code service
   * Hosted on GitHub and not reason to move this


## Requirements
* Website
   * Basic PWG organization information: About page, Officers, Meetings, Members & How to Join
   * Workgroup homepages
      * About
      * Approved documents
      * Draft documents
* FTP site
   * Legacy FTP URL document access 
* Email
   * Role-based email addresses for roles named in Roles & Responsibilities
      * Forwarding
      * Webmail
      * IMAP
   * Mailing lists
      * Subscribe / Unsubscribe with captcha
      * Archives
* Document management
   * Approved documents publication
      * Also via "public" HTTP URLs
   * Draft document management
      * Document access
      * Commenting etc.
   * Errata reporting for published documents
* Account Management
   * Single account for all services? Or separate accounts for each?
   * Member accounts vs. non-member accounts?



