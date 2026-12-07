<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="brand/logo-dark.png"><img src="brand/logo-light.png" alt="CoreHostCP" height="56"></picture></p>

<h1 align="center">CoreHostCP: a hosting control panel with undoable updates</h1>

<p align="center">A free, open-source hosting control panel for your own Linux server.<br>Websites, mail, DNS, databases and backups in one calm panel, with a snapshot before every update and one click to go back.</p>

<p align="center">
<a href="https://corehostcp.com/"><b>Website</b></a> ·
<a href="https://corehostcp.com/download/"><b>Download</b></a> ·
<a href="https://corehostcp.com/docs/">Documentation</a> ·
<a href="https://corehostcp.com/features/">Features</a> ·
<a href="https://corehostcp.com/pro/">Free and Pro</a> ·
<a href="https://forum.corehostcp.com/">Forum</a> ·
<a href="https://corehostcp.com/news/">News</a>
</p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-overview-dark.webp"><img src="images/corehostcp-overview-light.webp" alt="The CoreHostCP Overview page with the server details, the counts and a list of what needs attention" width="960"></picture></p>

## What is CoreHostCP?

CoreHostCP is a hosting control panel for Linux servers, an alternative to CentOS Web Panel, cPanel, HestiaCP and CloudPanel for people who run their own server. It manages websites and PHP, mail, DNS, databases, backups and users from one panel, and it installs from a USB stick or with a single command.

The reason to choose it is that updates can be undone. Before CoreHostCP installs updates it takes a snapshot of the system disk and checks the server afterwards. If something breaks, you go back with one click.

## Why people use it

- **Updates you can undo.** A snapshot before every update and a health check after it.
- **Secure from the first minute.** Firewall, fail2ban, a web application firewall, SELinux where it exists, two-factor login. The panel never runs as root.
- **Everything in one place.** Websites, PHP, mail, DNS, databases, backups, files and users.
- **Free is the whole panel.** The Free edition is open source (GPL-3.0-or-later) and never expires.
- **Works on a phone.** Every page is made for a small screen too.
- **Plain language.** The panel says in words what needs attention and offers a button that fixes it.

## Supported systems

| System | Versions |
|---|---|
| AlmaLinux | 8, 9 and 10 |
| Rocky Linux | 8, 9 and 10 |
| Debian | 12 and 13 |
| Ubuntu Server LTS | 24.04 and 26.04 |
| Oracle Linux | 9 and 10 |

Tested on twelve systems, each installed from scratch. See [Supported systems](https://corehostcp.com/systems/).

## Features

### A calm Overview that tells you what needs attention

Live health, the services and a few system facts on one page. A list says in plain words what needs attention, with a Fix it button when CoreHostCP can repair it for you.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-overview-dark.webp"><img src="images/corehostcp-overview-light.webp" alt="The CoreHostCP Overview page with the server details, the counts and a list of what needs attention" width="900"></picture></p>

### Updates you can undo

Update safely takes a snapshot of the system disk, installs the updates and runs a health check. If a service fails, one click takes you back. Security updates run every night, the rest in a window you choose.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-updates-dark.webp"><img src="images/corehostcp-updates-light.webp" alt="The CoreHostCP Updates page with the snapshot taken before an update and the button to roll back" width="900"></picture></p>

### Secure from the first minute

SELinux where the system has it, a firewall and fail2ban from the first install, a ModSecurity web application firewall with the Core Rule Set, an SSH login check, two-factor login and one Security score.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-security-dark.webp"><img src="images/corehostcp-security-light.webp" alt="The CoreHostCP Security page with the security score and the checks" width="900"></picture></p>

### Websites, PHP and apps

Free HTTPS certificates, several PHP versions side by side with settings per website, an app installer with WordPress and phpBB, and your own programs kept running.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-websites-dark.webp"><img src="images/corehostcp-websites-light.webp" alt="The CoreHostCP Websites page with the list of websites and their PHP versions" width="900"></picture></p>

### Settings per website

PHP memory, upload size and time limit, redirects, a password on a folder, maintenance mode with your own visitor page and FTP or SFTP accounts locked to one folder.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-edit-web-dark.webp"><img src="images/corehostcp-edit-web-light.webp" alt="The CoreHostCP page to edit one website with its PHP settings" width="900"></picture></p>

### Mail that passes the checks

Mail domains, mailboxes, aliases, webmail, spam and virus filtering, and signing records for outgoing mail (DKIM, SPF and DMARC), with one mail health page.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-mailboxes-dark.webp"><img src="images/corehostcp-mailboxes-light.webp" alt="The CoreHostCP Mailboxes page with mailboxes and their sizes" width="900"></picture></p>

### DNS and nameservers

Zones and records for your domains. Set your two nameservers once and every new account and zone uses them.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-dns-records-dark.webp"><img src="images/corehostcp-dns-records-light.webp" alt="The CoreHostCP DNS page with the records of a domain" width="900"></picture></p>

### Databases

Databases and users per account, and phpMyAdmin with one-click sign-in, so nobody types a database password.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-databases-dark.webp"><img src="images/corehostcp-databases-light.webp" alt="The CoreHostCP Databases page" width="900"></picture></p>

### Backups

Back up the databases, mail, files and settings of an account, then download or restore the backup. Moving accounts from an older control panel is built in.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-backups-dark.webp"><img src="images/corehostcp-backups-light.webp" alt="The CoreHostCP Backups page" width="900"></picture></p>

### File manager and web terminal

A file manager with drag and drop upload, editing, compress and extract, and a trash. The web terminal stays off until an administrator switches it on.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-files-dark.webp"><img src="images/corehostcp-files-light.webp" alt="The CoreHostCP file manager" width="900"></picture></p>

### Users and permissions

Every account belongs to a package. A preset decides what its users may do, and one user can differ with a switch per function.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-permissions-dark.webp"><img src="images/corehostcp-permissions-light.webp" alt="The CoreHostCP page for users and permissions" width="900"></picture></p>

### On a phone

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/corehostcp-phone-overview-dark.webp"><img src="images/corehostcp-phone-overview-light.webp" alt="The CoreHostCP Overview page on a phone" width="320"></picture></p>

The full list is on the [features page](https://corehostcp.com/features/).

## Free, Pro and Hub

| | Free | Pro | Hub |
|---|---|---|---|
| The whole panel: websites, mail, DNS, databases, backups, security, safe updates | yes | yes | yes |
| Staging, smart backups, update preview, limits per account | | yes | yes |
| Gateway for connected servers and the billing API with the WHMCS module | | yes | yes |
| Several hubs in one network | | | yes |

Your sites keep running in every edition. Every feature, edition by edition, with how far each one is: [Free, Pro and Hub compared](https://corehostcp.com/pro/).

## Install

Download the installer stick or follow the install guide on the website:

- [Download](https://corehostcp.com/download/)
- [Install from a USB stick](https://corehostcp.com/docs/usb-install/)
- [Updates and snapshots](https://corehostcp.com/docs/updates-snapshots/)
- [Websites and PHP](https://corehostcp.com/docs/websites-php/)
- [The security checklist](https://corehostcp.com/docs/security/)
- [All documentation](https://corehostcp.com/docs/)

## Questions, help and news

- Ask or share in the [forum](https://forum.corehostcp.com/).
- Release notes and announcements are on the [news page](https://corehostcp.com/news/).
- See [SUPPORT.md](SUPPORT.md) for how to reach us, and [SECURITY.md](SECURITY.md) to report a vulnerability.

## About

CoreHostCP is made by [DT2BApps](https://dt2bapps.com/) in the Netherlands. This repository holds the public information: text, screenshots and links. The panel is downloaded from [corehostcp.com](https://corehostcp.com/download/).

The name CoreHostCP and the logo belong to DT2BApps, see [NOTICE.md](NOTICE.md).
