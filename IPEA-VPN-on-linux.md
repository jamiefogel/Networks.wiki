REQUIREMENTS
* Make sure you have openvpn installed (if not, sudo apt install openvpn)
* Make sure you have remmina installed
* Make sure you have the IPEA VPN files *.ovpn, *.key, *.p12

CONNECT TO THE VPN
* Open the terminal
* Navigate to where the IPEA VPN files are
* Run: sudo openvpn FILENAME.ovpn
* Type sudo password
* Type IPEA user and password
* If connection is successfully established you should see the message on the last terminal row: Initialization Sequence Completed

REMOTE DESKTOP REMMINA
* Open remmina after connecting to the VPN using the steps above
* Click on the button '+' for a new connection (you only have to add a new connection once, the 1st time you set it up. After the 1st time, the connection details will be saved and you only need to click on the saved connection to connect again).
* Choose RDP protocol
* Server IPs: STATA 10.1.2.142 SBSB 10.1.2.235  (you have to create one RDP connection for each server)
* Username & password: same username and password used for the VPN connection above
* Domain: ipea.gov.br
* Click on save & connect

You should have connection to via remote desktop at this point.

CHECKING THE EXPIRATION DATE OF IPEA CERTIFICATES
* On the terminal, after navigating to the folder where the ovpn files are, run the following

`openssl pkcs12 -in vpn1-UDP4-1197-p13861161.p12 -nokeys -cacerts -out ca-cert.pem`

`openssl x509 -in ca-cert.pem -noout -dates`

When it asks for password, just press enter


RECEIVING VPN FILES
* They are usually available at nuvem.ipea.gov.br
* They might also send emails to webmail.ipea.gov.br

