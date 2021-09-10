# jmh压测周报-0910
## proxy及jdbc性能对比
|qps|proxy-0909|proxy-0910|性能对比0909-0910|
|-|-|-|-|
|thread1|1672.014|1584.774|-5.00%|
|thread20|48032.670|48064.973|0.00%|
|thread100|97786.358|98555.810|0.00%|
|thread200|106966.089|107331.658|0.00%|
|moniter|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210534903&to=1631210654839&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210534903&to=1631210654839&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|||

|qps|sharding-jdbc-5.0.0-0909|sharding-jdbc-5.0.0-0910|性能对比0909-0910|
|-|-|-|-|
|thread1||||
|thread20||||
|thread100||||
|thread200||||
|moniter|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210926547&to=1631210951515&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210926547&to=1631210951515&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|||

## proxy|sharding-jdbc-5.0.0|mycat|dble|tidb|sharding-jdbc-4.1.1|pure-jdbc|sharding-jdbc-3.1.0.1|proxy-4.1.1当日数据
|qps|proxy|sharding-jdbc-5.0.0|mycat|dble|tidb|sharding-jdbc-4.1.1|pure-jdbc|sharding-jdbc-3.1.0.1|proxy-4.1.1-0910|
|-|-|-|-|-|-|-|-|-|-|
|thread1|1584.774||1521.936|1860.548|1752.433||7188.083|||
|thread20|48064.973||44511.038|86069.828|38825.576||148775.513|||
|thread100|98555.810||77370.533|119057.203|64829.760||278567.620|||
|thread200|107331.658||80593.356|124321.571|71405.310||273967.116|||
|moniter|[proxy监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210534903&to=1631210654839&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-5.0.0监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631210926547&to=1631210951515&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[mycat监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631211131940&to=1631211251422&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[dble监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631211630237&to=1631211750231&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[tidb监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631212117779&to=1631212237277&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-4.1.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631212492731&to=1631212507191&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[pure-jdbc监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631212656143&to=1631212775871&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[sharding-jdbc-3.1.0.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631213033605&to=1631213048027&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|[proxy-4.1.1监控](=HYPERLINK("http://10.4.2.243:3000/d/MQWgroiiz/mysql-overview?orgId=1&from=1631213104783&to=1631213120289&var-interval=$__auto_interval_interval&var-host=10.4.2.245:3306","Grafana"))|

