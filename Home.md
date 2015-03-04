Welcome to the Ztools (Zikula system tools) wiki!
------------------------

This module Provides administrators of Zikula sites with various tools. For each of them separate tab exists in module admin panel.
- System information
- Client (browser) information
- Backup database
- PHP code execution
All aspects of displayed information is configurable in module settings section.
Access system allows site administrators to give  partial admin rights to a group (for example Site managers), and they will have access to some of the information, and to menu to make database backups.

## System information
Here you will find:

### General info
- Hosting admin panel - link to admin panel, from your hosting provider (configurable via settings)
- System information (like: Linux, Apache, PHP 5.4.35)
- Server IP address and port (like 12.112.125.111:80)
- See details - go to page to analyze IP
- Site root directory

### Database info
- Database admin panel - link to admin panel, from your hosting provider (configurable via settings)
- Database server (like: MySQL 5.5.40-cll)
- Database driver (like pdo_mysql)
- Database host
- Database name

### PHP info
- Link to show on separate page, or directly in same page (configurable via settings)

## Client (browser) information
Here you will find:

### General info
- User IP address and port
- See details - go to page to analyze IP

### Browser info
- User agent (like: Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/...)
- See details - go to page to analyze user agent
- Accept language (like: en-US,en;q=0.8)
- Accept (like: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8)
- Cookies (Display on new page)

## Backup database

### Create backup
- Selected tables only - provide opportunity to backup selected tables only. By default all tables database in database are exported.
- Export method - three methods are supported
    1. Mysql dump in pure php/sql code.
    2. Mysqldump with execution of mysqldump utility provided from MySql (shell command executed from the site).
    3. Ztools original code.
- Compression - may select none, or Gzip.
- Create becup - start the procedure (may take long). 
- Backups directory - configurable place, where backups are stored on the server. Usually in userdata sub directory in site root.

### Past backups
- List with past database backups, available in above mentioned directory.
- Info for total files and occupied space.
- Download - possibility to download selected file from the list.
- Delete - possibility to delete selected files from the list (multi-select supported).
- Restore (not yet ready!)

## PHP code execution

This section is for developers. Provide powerful mechanism to execute code snippets, from within Zikula environment (system core functions and classes available).

Possibilities:
- List of scripts, store in secure plase on the server.
- Create, edit, delete, execute, download each script.
- Suitable code editor is providet (CodeMirror).
