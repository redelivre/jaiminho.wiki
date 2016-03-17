find -iname "*.php" >list

xgettext -k_e -k__ --from-code utf-8  -f list -o languages/jaiminho.pot