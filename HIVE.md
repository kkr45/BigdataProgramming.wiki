# Hive : Sql like query language for Hadoop:
## Hive is one among many of hadoop eco-system which gives sql like querying functionality on structured data and uses map reduce algorithm of hadoop and hdfs.
### Two different sets have been given one on petrol and other is olympic data.
Different queries have been run on petrol data:
## Petrol Table has been created using:
****create table petroldata(districtid string,dib_name string,buyrate string,sellrate string,volume_in_ltr int,volume_out_ltr int,year int);
****load data local inpath '/home/Cloudera/Downloads/petrol.txt' into table petroldata;
## Some query outputs:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task1-c1.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task1-c2.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task1-c4.png)   
## Olympic table is created similarly as mentioned above with corresponding coloumn names:
## Some query outputs:
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task2-c1.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task2-c3.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task2-c4.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/task2-c5.png)
## Bonus task of splitting and joining is done:
outputs:    
 ![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/bonusInsert2.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/bonus1.png)
![](https://github.com/kkr45/BigdataProgramming/blob/master/Icp4/bonus2.png)
Conclusion:
**Hive architecture has been understood**
**Various intuitive hive queries have been run.**
**Conclusions could be drown from queries based on data **
