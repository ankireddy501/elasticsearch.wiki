# How to start the elasticsearch 
cd c:\kibana\elasticsearch-6.1.1\bin

elasticsearch.bat
# How to Access the elasticsearch & Populating the mappings and test data

http://localhost:9200

**How to find the total number of indices**

http://localhost:9200/_cat/indices

**Navigate to account data folder** 

cd c:\kibana\data\accounts

curl -H Content-Type:application/x-ndjson -XPUT localhost:9200/bank/account/_bulk --data-binary @accounts.json

**Navigate to the logs data folder** 

cd c:\kibana\data\logs.jsonl

**Creating the index and adding the mappings to index called logstash-2015.05.20**

curl -H Content-Type:application/json -XPUT localhost:9200/logstash-2015.05.20 --data-binary @mappings.txt

**Creating the index and adding the mappings to index called logstash-2015.05.19**

curl -H Content-Type:application/json -XPUT localhost:9200/logstash-2015.05.19 --data-binary @mappings.txt

**Creating the index and adding the mappings to index called logstash-2015.05.18**

curl -H Content-Type:application/json -XPUT localhost:9200/logstash-2015.05.18 --data-binary @mappings.txt

**Populating the logs data **

curl -H Content-Type:application/x-ndjson -XPUT localhost:9200/_bulk --data-binary @logs.jsonl

# How to start the kibana
cd U:\kibana\kibana-6.1.2-windows-x86_64\bin

kibana.bat
# How to access the kibana & create the index 

http://localhost:5601/

![kibana landing page](https://github.com/ankireddy501/elasticsearch/blob/master/kibana_landing.png)

![Settings and Index Patterns](https://github.com/ankireddy501/elasticsearch/blob/master/Settings.png)

![kibana landing page](https://github.com/ankireddy501/elasticsearch/blob/master/Create_Index_Pattern.png)

![configure time filter filed](https://github.com/ankireddy501/elasticsearch/blob/master/configure_time_filter_filed.png)

![create visualization](https://github.com/ankireddy501/elasticsearch/blob/master/Create_Visualization.png)

![Coordinator Map](https://github.com/ankireddy501/elasticsearch/blob/master/Coordinate_Map.png)

![Coordinator Map Result](https://github.com/ankireddy501/elasticsearch/blob/master/Coordinate_Map_Result.png)
