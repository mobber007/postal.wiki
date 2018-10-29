To get up and running quickly, you can follow these steps. You'll have a basic Postal installation ready to go in in less than 10 minutes.

Provision a new server running Ubuntu 16.04 LTS. This can be from any provider. We use Digital Ocean for testing.

Login to your new server as root and run the following command to install Postal:

`curl https://raw.githubusercontent.com/mobber007/postal/master/script/install/ubuntu1604.sh | sh`

Secure with Lent's Encrypt

`sudo add-apt-repository ppa:certbot/certbot`

sudo apt-get update

`sudo apt install python-certbot-nginx`

`sudo nano /etc/nginx/sites-available/default`
`...
server_name example.com;
...`
`sudo nginx -t`
`sudo systemctl reload nginx`
`sudo certbot --nginx -d example.com`

***

Create a new user for you to login with:

***

`postal make-user`

Access your Postal installation in a web browser. You'll start with an SSL warning because the certificate isn't valid but you can fix that later.

You should also be able to access the SMTP server on port 25.

Next steps
Now your installation is active, there are a few things you can look at doing next.

Change your MySQL & RabbitMQ passwords. By default they are set to p0stalpassw0rd and the MySQL root password is blank.

Replace the self signed certificates in /etc/nginx/ssl/postal.cert with something proper. You can use something like CertBot to get you one for free through Let's Encrypt.

Set up your DNS appropriately, see the guide for full details.

Configure spam & virus checking, see the guide for full details

Configure click/open tracking, see the guide for full details.

Configure Postal to start on boot