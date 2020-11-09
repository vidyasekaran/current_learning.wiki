https://howtodoinjava.com/microservices/elk-stack-tutorial-example/
https://www.youtube.com/watch?v=9g-h1biMn2E


downloaded  elk in D:\softwares
downloaded code and setup in STS D:\workspace\elk-example-spring-boot


1. Download and start kibana D:\softwares\kibana-7.4.2-windows-x86_64\kibana-7.4.2-windows-x86_64\bin>kibana.bat

Access it  http://localhost:5601/

In Kibana - Click on Management - Dev Tools - in Console put below json to create index and put dummy document

PUT /javatechie
{
   "settings":{
     "index":{
       "number_of_shards" :3,
       "number_of_replicas":2
      }
    }
}

Put dummy document to above index

POST /javatechie/default/
{
 "name":"event processing",
 "instructor":{
 "firstName":"java",
 "lastName":"techie"
 }
}

2.Make below config changes to incorporate index created above "/javatechie" with time "javatechie-%{+yyyy.MM.dd}"
in logstash config D:\softwares\logstash-7.4.2\logstash-7.4.2\config\logstash.conf. If you have multiple microservices all
microservices should write to same log file- you need to write log to same file if you have different microservices

input {
  file {
    type => "java"
    path => "E:/build_complete_microservices/elk-example-spring-boot/elk-example.log"
    codec => multiline {
      pattern => "^%{YEAR}-%{MONTHNUM}-%{MONTHDAY} %{TIME}.*"
      negate => "true"
      what => "previous"
    }
  }
}
 
# Sending properly parsed log events to elasticsearch
elasticsearch {
    hosts => ["localhost:9200"]
    index => "javatechie-%{+yyyy.MM.dd}"
  }
}


Restart Logstash
D:\softwares\logstash-7.4.2\logstash-7.4.2\bin>logstash -f logstash.conf

Start ElasticSearch
D:\softwares\elasticsearch-7.4.2-windows-x86_64\elasticsearch-7.4.2\bin>elasticsearch.bat



