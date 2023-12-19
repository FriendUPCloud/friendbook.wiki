**FriendBook Installation Instructions**

1. **Clone Repositories**
   ```
   git clone https://github.com/friendupcloud/friendup
   git clone https://github.com/friendupcloud/friendbook
   ```

2. **Install and Build FriendUP**

   _Installation Instructions for FriendUP:_
   ------------------------------------------
   1. Clone the FriendUP repository:
      ```
      git clone https://github.com/friendupcloud/friendup
      ```

   2. Navigate to the cloned directory:
      ```
      cd friendup/
      ```

   3. Install the following dependencies for Ubuntu 20.04:
      ```
      sudo apt install software-properties-common
      sudo add-apt-repository ppa:ondrej/php
      sudo apt update
      sudo apt-get install bash libssh2-1-dev libssh-dev libssl-dev libaio-dev mysql-server php7.4-cli php7.4-gd php7.4-imap php7.4-mysql php7.4-curl libmysqlclient-dev build-essential libmatheval-dev libmagic-dev libgd-dev libuv1 rsync valgrind-dbg libxml2-dev php7.4-readline cmake ssh make libsmbclient-dev libwebsockets-dev libsqlite3-dev
      ```

   4. Check out the desired branch, for example, the feature branch for FriendBook:
      ```
      git checkout feature/friendbook
      ```

   5. Run the following commands to build and install FriendUP:
      ```
      make clean setup
      make compile
      make install
      ```

   6. After the installation, you can start the Friend Core server:
      ```
      cd build/
      ./FriendCore
      ```

   7. To stop the Friend Core server, use CTRL+C.

3. **Install FriendBook**
   Navigate to the FriendBook directory and install:
   ```
   cd ../friendbook/
   sh requirements.sh
   sh install.sh
   ```

   This will install FriendBook on your computer. When you log out and in again from your X11 session, Friend will start in FriendBook mode automatically.