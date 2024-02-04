    # # Use this video link for downoad MongoDB .deb 
   ### file https://youtu.be/f4oPDjYMdF4?si=SlTS9mr08a015yW3
   **Then use this command in ubuntu**
   sudo dpkg -i mongodb-compass_1.42.0_amd64.deb
   * 88  sudo service mongod start
*    89  cat /etc/lsb-release
*    90  sudo apt-get install gnupg curl
*    91  curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc |    sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg    --dearmor
*    92  sudo touch /etc/apt/sources.list.d/mongodb-org-7.0.list
*    93  ls -ltrh /etc/apt/sources.list.d/mongodb-org-7.0.list
*    94  echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
*    95  more /etc/apt/sources.list.d/mongodb-org-7.0.list
*    96  sudo apt-get update
*    97  sudo apt-get install -y mongodb-org
*    98  mongosh
*    99  sudo systemctl status mongod
*   100  sudo systemctl start mongod
*   101  sudo systemctl status mongod
*   102  sudo systemctl enable mongod
*   103  sudo systemctl status mongod
*   104  mongosh
*  
