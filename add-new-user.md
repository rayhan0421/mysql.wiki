     mysql> CREATE USER 'finley'@'localhost' IDENTIFIED BY 'some_pass';
     mysql> GRANT ALL PRIVILEGES ON *.* TO 'finley'@'localhost'
      ->     WITH GRANT OPTION;
     mysql> CREATE USER 'finley'@'%' IDENTIFIED BY 'some_pass';
    mysql> GRANT ALL PRIVILEGES ON *.* TO 'finley'@'%'
      ->     WITH GRANT OPTION;
   mysql> CREATE USER 'admin'@'localhost' IDENTIFIED BY 'admin_pass';
   mysql> GRANT RELOAD,PROCESS ON *.* TO 'admin'@'localhost';
   mysql> CREATE USER 'dummy'@'localhost';