ON CA SYSTEM
firewall-cmd --permanent --add-port=22/*
firewall-cmd --reload
make sure sshd is running 

ON CA SYSTEM
cd /etc/pki/CA
touch index.txt
echo 1000 > serial
openssl genrsa -des3 -out private/cakey.pem 2048
openssl req -new -x509 -days 365 -key private/cakey.pem -out cacert.pem

*ON web server
openssl req -newkey rsa:2048 -keyout websrv.key -out websrv.csr
scp websrv.csr root@<ca ip>:/etc/pki/CA

*On CA
openssl ca -out websrv.crt -infiles websrv.csr
scp websrv.crt root@<websrv ip>:/

* ON webserver copy files 
web server certificate /etc/pki/tls/certs
web server private key : /etc/pki/tls/private
yum -y install mod_ssl
*update /etc/httpd/conf.d/ssl.conf
SSLCertificateFile match name and path of certificate
SSLCertificateKeyFile make sur ethe path and filename match key file
firewall-cmd --permanent --add-port=443/*
sysemtctl restart httpd


