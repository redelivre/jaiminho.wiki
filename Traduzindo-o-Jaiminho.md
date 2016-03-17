Para obter um arquivo de .po que permite realizar a tradução do jaiminho faça os seguintes comandos em seu console,l você precisa de ter o gettext instalado em seu linux.

find -iname "*.php" >list

xgettext -k_e -k__ --from-code utf-8  -f list -o languages/jaiminho.pot