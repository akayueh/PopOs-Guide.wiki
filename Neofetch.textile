How to install neofetch and enable it in bash shell

sudo apt install neofetch -y

## add neofetch to bashrc

cat <<EOT >> /var/lib/pgsql/9.3/data/pg_hba.conf
# Added neofetch when opening a terminal
if [ -f /usr/bin/neofetch ]
then
        neofetch
fi
EOT





