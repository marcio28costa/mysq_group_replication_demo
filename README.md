# MySQL InnoDB Cluster - Laboratório Oracle Linux 10

## Visão Geral

Este projeto demonstra a construção de um ambiente MySQL InnoDB Cluster
utilizando:

-   Oracle Linux 10
-   MySQL 8.4
-   4 instâncias na mesma máquina
-   MySQL Shell
-   Base de dados de exemplo world

O objetivo é demonstrar a implementação prática do Group Replication e
preparar o ambiente para cenários futuros de alta disponibilidade com
failover automático.

------------------------------------------------------------------------

## Arquitetura do Ambiente

  Instância   Porta   Função Inicial
  ----------- ------- ----------------
  mysql1      3306    Primário
  mysql2      3307    Secundário
  mysql3      3308    Secundário
  mysql4      3309    Secundário

> Todas as instâncias executam no mesmo host, diferenciadas por porta e
> diretório de dados.

------------------------------------------------------------------------

## Estrutura de Diretórios

``` bash
mkdir /mysql
cd /mysql
mkdir 3306 3307 3308 3309
```

Cada instância possui: - datadir - socket - log-error - pid-file

------------------------------------------------------------------------

## Inicialização das Instâncias

``` bash
mysqld --defaults-file=/mysql/my3306.cnf --initialize-insecure --user=mysql
mysqld --defaults-file=/mysql/my3306.cnf --user=mysql --daemonize
```

Repetir para as portas 3307, 3308 e 3309.

------------------------------------------------------------------------

## Importação da Base World

``` bash
wget https://downloads.mysql.com/docs/world-db.zip
unzip world-db.zip
cd world-db
mysql -uroot --password= -h127.0.0.1 -P3306
source world.sql
```

------------------------------------------------------------------------

## Criação do Cluster

``` javascript
var cluster = dba.createCluster('MySQLBR');
cluster.addInstance('rep:rep@127.0.0.1:3307');
cluster.addInstance('rep:rep@127.0.0.1:3308');
cluster.addInstance('rep:rep@127.0.0.1:3309');
cluster.status();
```

------------------------------------------------------------------------

## Validações

``` sql
SELECT * FROM performance_schema.replication_group_members;
SHOW STATUS LIKE '%group_replication%';
```

------------------------------------------------------------------------

## Próximos Passos

-   Implementação de ProxySQL
-   Balanceamento de carga
-   Failover automático
-   Separação de leitura e escrita

------------------------------------------------------------------------

## Referências

https://dev.mysql.com/doc/refman/8.4/en/group-replication.html\
https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-innodb-cluster.html
