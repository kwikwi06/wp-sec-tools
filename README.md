# WP & Sysadmin Security Toolbox (wp-sec-tools)

A free, lightweight, **100% client-side** toolbox for WordPress administrators, web developers, and sysadmins. No backend, no tracking, no data ever leaves your browser.

🔗 **Live App:** [https://kwikwi06.github.io/wp-sec-tools/](https://kwikwi06.github.io/wp-sec-tools/)

---

## 🛠️ Included Tools (EN)

1. **[WP & Apache Security Config Generator](https://kwikwi06.github.io/wp-sec-tools/index.html)**
   * Generate hardened `.htaccess` rules (Force HTTPS 301, security headers, block `xmlrpc.php`, disable directory listing, protect `wp-config.php` & `.env`, GZIP compression, browser caching).
   * Generate `wp-config.php` security & performance constants (`DISALLOW_FILE_EDIT`, `FORCE_SSL_ADMIN`, post revisions limit, safe debug logging, PHP memory limit).

2. **[Email DNS Record Generator (SPF / DMARC / DKIM)](https://kwikwi06.github.io/wp-sec-tools/dns-email.html)**
   * Build valid **SPF** TXT records in seconds (Microsoft 365, Google Workspace, OVHcloud, Infomaniak, Brevo, custom IPs/includes).
   * Generate **DMARC** policies (`none`, `quarantine`, `reject`, alignment & `rua` reporting).
   * Quick **DKIM** record formatter and setup guide.

3. **[Docker Compose Generator](https://kwikwi06.github.io/wp-sec-tools/docker-compose.html)**
   * Visually assemble a production-ready `docker-compose.yml` stack: **WordPress**, **MariaDB 11**, **Redis** object cache, **Caddy** (auto HTTPS) or **Nginx** reverse proxy, **phpMyAdmin**, and **Portainer CE**.

### Why use these tools?
* **100% Privacy:** Everything runs locally in your browser via pure HTML/CSS/JavaScript.
* **Bilingual:** Instant FR / EN toggle on every page.
* **One-click Copy & Download:** Export `.htaccess`, `.php`, or `docker-compose.yml` files immediately.

---

## 🇫🇷 Présentation (FR)

Une boîte à outils gratuite, rapide et **100 % côté client** conçue pour les administrateurs WordPress, développeurs web et sysadmins. Aucun serveur, aucun envoi de données : tout s'exécute directement dans votre navigateur.

🔗 **Accéder aux outils en ligne :** [https://kwikwi06.github.io/wp-sec-tools/](https://kwikwi06.github.io/wp-sec-tools/)

### 🛠️ Outils inclus

1. **[Générateur de Configuration Sécurité WordPress & Apache](https://kwikwi06.github.io/wp-sec-tools/index.html)**
   * Générez un fichier `.htaccess` sécurisé et optimisé (redirection HTTPS 301, en-têtes de sécurité HTTP, blocage de `xmlrpc.php`, désactivation du listing de dossiers, protection de `wp-config.php`/`.env`, compression GZIP, cache navigateur).
   * Générez vos constantes `wp-config.php` (`DISALLOW_FILE_EDIT`, `FORCE_SSL_ADMIN`, limite de révisions, mode debug sécurisé, mémoire PHP).

2. **[Générateur DNS Email (SPF / DMARC / DKIM)](https://kwikwi06.github.io/wp-sec-tools/dns-email.html)**
   * Créez vos enregistrements **SPF** en quelques clics (Microsoft 365, Google Workspace, OVHcloud, Infomaniak, Brevo, IP/includes personnalisés).
   * Configurez votre politique **DMARC** (`none`, `quarantine`, `reject`, alignement et rapports `rua`).
   * Guide et formatage rapide **DKIM**.

3. **[Générateur docker-compose.yml](https://kwikwi06.github.io/wp-sec-tools/docker-compose.html)**
   * Assemblez visuellement votre stack Docker : **WordPress**, **MariaDB 11**, **Redis**, reverse proxy **Caddy** (SSL automatique) ou **Nginx**, **phpMyAdmin** et **Portainer CE**.

---

## ⚠️ Disclaimer / Avertissement
Always back up your existing configuration files (`.htaccess`, `wp-config.php`, DNS zone) and replace default `CHANGE_ME` passwords before deploying to production.

## License
MIT