== Current System
Our current infrastructure consists of the following:
* HTTP Service
   * Static pages
   * Dynamo system (PHP + database + website user accounts) for dynamic content
      * Approved document errata reporting system
      * Blog postings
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
   * Mailing lists
