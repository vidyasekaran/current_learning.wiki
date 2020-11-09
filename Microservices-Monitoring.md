Spring Boot - Monitoring Spring Boot Microservices using Promethius thru micrometer
--------------------------------------------------

https://www.youtube.com/watch?v=2wr9njNdywk



1. https://prometheus.io/docs/prometheus/latest/getting_started/

2. cd D:\softwares\prometheus-2.22.1.windows-amd64 > double click on "prometheus.exe" and promethus starts up and listens on http://localhost:8080

3. git clone and setup in local E:\build_complete_microservices\spring-boot-micrometer-master
https://github.com/Java-Techie-jt/spring-boot-micrometer

Copy prometheus.yml from prometheus software and copy it in springboot project "E:\build_complete_microservices\spring-boot-micrometer-master"
and put server and port 127.0.0.1 and 9090 where prometheus server listens and also springboot server port number in -targets['127.0.01:8080']

scrape_configs:
   The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'
     metrics_path defaults to '/metrics'
     scheme defaults to 'http'.
    static_configs:
    - targets: ['127.0.0.1:9090']

  - job_name: 'spring-actuator'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 5s
    static_configs:
    - targets: ['127.0.0.1:8080']


4. start up springboot project and hit microservies multiple times @  http://localhost:8080/message
5. go to http://localhost:9090/  select any stats and see result in promethus graph.


