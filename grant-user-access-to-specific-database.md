         mysql> CREATE USER 'custom'@'localhost' IDENTIFIED BY 'obscure';
        mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP
         ->     ON bankaccount.*
        ->     TO 'custom'@'localhost';
       mysql> CREATE USER 'custom'@'host47.example.com' IDENTIFIED BY 'obscure';
       mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP
       ->     ON expenses.*
        ->     TO 'custom'@'host47.example.com';
     mysql> CREATE USER 'custom'@'%.example.com' IDENTIFIED BY 'obscure';
    mysql> GRANT SELECT,INSERT,UPDATE,DELETE,CREATE,DROP
      ->     ON customer.*
     ->     TO 'custom'@'%.example.com';