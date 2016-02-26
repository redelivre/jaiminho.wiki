#Instalação:

Instale o o SendPress em seguida instale o Jaiminho. A instalação padrão de plugins do wordpress, resolve todos os problemas.

#Resolvendo o problema na pré-visualização das mensagens:

Existe duas formas de resolver este problema.

1) No menu Configurações do Jaiminho Selecione a aba Avançado e procure pela caixa Optional Settings e em seguida selecione a checkbox "Use old permalink with ?sendpress=. "

2) Insira a seguinte configuração no seu apache2.conf

`<Directory /var/www/html/redelivre/src/>`
`RewriteEngine On`
`RewriteBase /redelivre/src/`
`RewriteRule ^index\.php$ - [L]`

`# add a trailing slash to /wp-admin`
`RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ wp-admin/ [R=301,L]`

`RewriteCond %{REQUEST_FILENAME} -f [OR]`
`RewriteCond %{REQUEST_FILENAME} -d`
`RewriteRule ^ - [L]`
`RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*)  [L]`
`RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$  [L]`
`RewriteRule . index.php [L]`

`</Directory>`

fonte: http://wordpress.stackexchange.com/questions/994/setting-up-wordpress-with-custom-permalinks-and-no-htaccess-file/1003#1003

