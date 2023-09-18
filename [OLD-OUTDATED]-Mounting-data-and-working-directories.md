After logging in at the linux graphtool server, we go to:

`cd ~/labormkt/`

There will be two bash files to mount our directories of interest:

**access_lbmktrafa.sh** content:

`#!/bin/bash`

`systemctl --user start gvfs-daemon && gio mount smb://storage6/usuarios/labormkt_rafaelpereira && ln -s /run/user/$(id -u)/gvfs/'smb-share:server=storage6,share=usuarios'/labormkt_rafaelpereira ~/labormkt`

**access_rais.sh** content:

`#!/bin/bash`

`systemctl --user start gvfs-daemon && gio mount smb://storage6/bases/DADOS/RESTRITO/RAIS && ln -s /run/user/$(id -u)/gvfs/'smb-share:server=storage6,share=bases'/DADOS/RESTRITO/RAIS ~/rais && gio mount smb://storage6/usuarios/labormkt_rafaelpereira && ln -s /run/user/$(id -u)/gvfs/'smb-share:server=storage6,share=usuarios'/labormkt_rafaelpereira ~/labormkt`

We run them by e.g.:

`bash ~/labormkt/acces_lbmktrafa.sh `

And alternatively:

`bash ~/labormkt/acces_rais.sh `

We fill out the fields as follows:

**User** [USERNAME]: OURUSERNAME

**Domain** [WORKGROUP]: ipea.gov.br

**Password**: OURPASS


