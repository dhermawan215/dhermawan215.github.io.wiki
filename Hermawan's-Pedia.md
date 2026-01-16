Welcome to the hermawan pedia

-------------------------------
- Laravel htaccess configuration for web hosting cpanel

<IfModule mod_rewrite.c>
RewriteEngine On
RewriteRule ^(.*)$ public/$1 [L]
</IfModule>