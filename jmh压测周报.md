# jmh压测周报-0910
## proxy及jdbc性能对比
|qps|proxy-0903|proxy-0910|性能对比0903-0910|
|-|-|-|-|
|thread1|1291.502|1608.288|24.00%|
|thread20|47978.228|48329.830|0.00%|
|thread100|99398.625|98926.699|0.00%|
|thread200|107031.536|108295.595|1.00%|
|moniter|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1630994720984&to=1630994840959&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631257819960&to=1631257940149&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|||

|qps|sharding-jdbc-5.0.0-0903|sharding-jdbc-5.0.0-0910|性能对比0903-0910|
|-|-|-|-|
|thread1|2072.030||-100.00%|
|thread20|100438.355||-100.00%|
|thread100|256112.644||-100.00%|
|thread200|264265.152||-100.00%|
|moniter|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1630998516953&to=1630998646903&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631258213788&to=1631258238162&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|||

## proxy|sharding-jdbc-5.0.0|mycat|dble|tidb|sharding-jdbc-4.1.1|pure-jdbc|sharding-jdbc-3.1.0.1|proxy-4.1.1当日数据
|qps|proxy|sharding-jdbc-5.0.0|mycat|dble|tidb|sharding-jdbc-4.1.1|pure-jdbc|sharding-jdbc-3.1.0.1|proxy-4.1.1-0910|
|-|-|-|-|-|-|-|-|-|-|
|thread1|1608.288||1530.640|1482.018|1711.810||7163.742|||
|thread20|48329.830||46996.249|87068.962|38713.856||151856.216|||
|thread100|98926.699||77014.753|117170.815|64923.562||281752.500|||
|thread200|108295.595||79270.898|124536.174|71444.699||273889.249|||
|moniter|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631257819960&to=1631257940149&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631258213788&to=1631258238162&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[mycat监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631258418215&to=1631258537735&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[dble监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631258917448&to=1631259037863&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[tidb监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631259406035&to=1631259525944&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-4.1.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631259781564&to=1631259796039&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[pure-jdbc监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631259945011&to=1631260065301&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-3.1.0.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631260323335&to=1631260337776&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[proxy-4.1.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631260394591&to=1631260410226&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|