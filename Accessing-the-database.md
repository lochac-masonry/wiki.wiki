MySQL allows each database user to be restricted to log in from specific hosts. By default, we specify a host of localhost - direct connections to such users are not possible from remote hosts. Connections can be made indirectly, either through a web application running on the same server (e.g. PHPMyAdmin) or an SSH tunnel. Instructions for connecting via an SSH tunnel are included below.

## SSH Tunnel - Manual process

Pre-requisites:

- MySQL client installed; `apt install mysql-client` on Ubuntu.
- SSH client installed; `apt install openssh-client` on Ubuntu.
- SSH access to the server, assumed to be via key.

Process:

1. Open a terminal and open an SSH tunnel forwarding a local (`-L`) port to the MySQL port (3306) on the database server:

   ```sh
   ssh -i SSH_KEY -L 127.0.0.1:LOCAL_PORT:localhost:3306 SSH_USER@lochac.sca.org
   ```

   Where:

   - `SSH_KEY` is the path to your SSH key.
   - `127.0.0.1` is a local IP address that will accept connections - this is technically optional but the default value resulted in an IPv6 error during testing.
   - `LOCAL_PORT` is the local port that will accept connections. 3306 would be a good choice if not already in use as it's the default assumed by the MySQL client.
   - `localhost` is the hostname of the database server from the perspective of the SSH server.
   - `3306` is the database server's port, to which connections will be forwarded.
   - `SSH_USER` is your username on the server.

1. Open another terminal and use the MySQL client to connect to the forwarded port:

   ```sh
   mysql -h 127.0.0.1 -P LOCAL_PORT -u DB_USER -p
   ```

   Where:

   - The host (`-h 127.0.0.1`) and port (`-P LOCAL_PORT`) match the values used when creating the tunnel.
   - `DB_USER` is the database user as which you want to connect.
   - `-p` causes the MySQL client to prompt for the password interactively, rather than passing it on the command line where it would be stored in your terminal history.

## SSH Tunnel - MySQL Workbench

Prerequisites:

- [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) installed.
- SSH access to the server, assumed to be via key.

Process:

Open MySQL Workbench and create a new database connection as per the settings shown below:

![image](https://user-images.githubusercontent.com/8778207/215143750-42fa193a-3c76-4482-807a-bb3ccaaba2ac.png)

Where:

- `SSH_USER` is your username on the server.
- `SSH_KEY` is the path to your SSH key.
- `DB_USER` is the database user as which you want to connect.
