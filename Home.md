# Installation

```
ssh ssh -i key.pem ubuntu@ip
sudo apt-get update
sudo apt-get install git nodejs npm
sudo ln -s /usr/bin/nodejs /usr/bin/node
sudo npm install -g forever bower
git clone https://github.com/staab/wedding-site.git
cd wedding-site
bower install
npm install
sudo forever server.js &
```