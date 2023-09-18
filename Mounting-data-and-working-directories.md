This is the new way to mount directories in the graph-tool linux server as of Sep 2023. After logging into the server, we can mount the following directories with the commands:



**DATA DIRECTORY**

`sudo mount -t cifs //storage6/bases/DADOS/RESTRITO/RAIS ~/rais -o  username=p13861161`


**WORKING DIRECTORY**

`sudo mount -t cifs //storage6/usuarios/labormkt_rafaelpereira ~/labormkt -o username=p13861161`



Password will be requested.