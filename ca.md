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
