How to install Neofetch and enable it in Bash shell

`sudo apt install neofetch -y

## add neofetch to bashrc

# Added neofetch when opening a terminal
if [ -f /usr/bin/neofetch ]
then
        neofetch
fi
EOT
`

