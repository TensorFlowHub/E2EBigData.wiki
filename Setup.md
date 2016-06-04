mkdir -p ~/.ssh
wget http://advancedspark.com/keys/pipeline-training-gce.pem ~/.ssh
chmod 600 ~/.ssh/pipeline-training-gce.pem
ssh -i ~/.ssh/pipeline-training-gce.pem pipeline-training@<your-cloud-instance-public-ip>


***
# What to get
 1. Get the image from Docker

 sudo docker pull fluxcapacitor/pipeline
2. See if local docker do contain the image
sudo docker images
3. run the services
 sudo docker run -it --privileged --name pipeline --net=host -m 48g fluxcapacitor/pipeline bash
***

# How to start
4. Starting services.
cd $PIPELINE_HOME && git pull && source $CONFIG_HOME/bash/pipeline.bashrc && $SCRIPTS_HOME/setup/RUNME_ONCE_LARGE.sh

***
# Check point
  Upon starting the services,  check the services are up and running. 
5. Check Kafka
kafka-topics --zookeeper 127.0.0.1:2181 --list
6. Spark
spark-submit --class org.apache.spark.examples.SparkPi --master spark://127.0.0.1:7077 $SPARK_EXAMPLES_JAR 10 
7. rest-submit-sparkpi-job.sh
8. pipeline-spark-shell.sh
9. pipeline-pyspark-shell.sh
10. pipeline-spark-sql.sh         spark-sql> show tables;
11. cqlsh                         cqlsh> use advancedspark;
12. zookeeper-shell 127.0.0.1:2181
13. mysql -u root -p 
14. netstat -an | grep 9083
15. redis-cli
16. start-hive-thriftserver.sh
17. jps -l
18. beeline -u jdbc:hive2://127.0.0.1:10000 -n hiveuser -p ''
19. stop-sparksubmitted-job.sh
20. jps -l.
21. pipeline-presto-kafka.sh
22. pipeline-presto-hive.sh
23. spark-sql --executor-memory=2GB
    spark-sql> select movies_hive_friendly.id, movies_hive_friendly.title, avg(ratings_hive_friendly.rating) as avg_rating from movies_hive_friendly, ratings_hive_friendly where movies_hive_friendly.id = ratings_hive_friendly.itemId group by movies_hive_friendly.id, movies_hive_friendly.title order by avg_rating desc limit 10;

***
# If server restarted ?

24. 
Start the Docker Container
sudo docker start pipeline
25. Attach to the Running Docker Container
sudo docker attach pipeline
26. Hit a few times to get a Docker Container prompt
Restart the Core Services
27. cd $PIPELINE_HOME && start-core-services-large.sh

***
# How to visualize? 

28. http://<ip>:6042/topics
Apache2 HTTP Server - HOME PAGE - ALWAYS START HERE IF LOST

http://<ip>
Kafka REST API Proxy

http://<ip>:6042/topics
Redis REST API Proxy (Webdis)

http://<ip>/redis/PING
{"PING":[true,"PONG"]}
Zeppelin Notebook Web UI

http://<ip>:8080
iPython/Jupyter/Tensorflow Notebook Web UI

http://<ip>:8754
Spark Master Admin Web UI

Note that the links within this page may be wonky due to absolute paths and incorrectly-assumed IP addresses within the UI itself. (ie. <ip>:4040, :4041, etc)
http://127.0.0.1:6060
Spark History Server UI

http://<ip>:5050
Spark Worker Admin Web UI

http://<ip>:6061
ElasticSearch REST API

Show the current ElasticSearch indexes
http://<ip>:9200/_cat/indices?v
Query the advancedspark index and item_ratings document type
http://<ip>:9200/advancedspark/item_ratings/_search?q=*&pretty
Kibana and Logstash

Main Kibana landing page
http://<ip>:5601
ElasticSearch Graph Plugin (graph data through Kibana)
http://<ip>:5601/app/graph
ElasticSearch Sense Plugin (run queries through Kibana)
http://<ip>:5601/app/sense
Ganglia

http://<ip>/ganglia
AirFlow

http://<ip>:3060/
Presto

http://<ip>:7060
Finagle-based Recommendation/Prediction Service

http://<ip>:5080/predict/12663/7
Flask-based Recommendation/Prediction Service

http://<ip>:5090/predict/12663/7
Flask-based Image Classification Service

http://<ip>:5070/classify/cropped_panda.jpg