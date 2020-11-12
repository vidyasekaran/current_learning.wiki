https://howtodoinjava.com/spring-cloud/spring-hystrix-circuit-breaker-tutorial/

We hit Student service thru School Service where annotation related to hystrix @HystrixCommand at service level and @EnableHystrixDashboard
@EnableCircuitBreaker at main class level is setup. 

Stop Student service and hit and http://localhost:9098/getSchoolDetails/abcschool
CIRCUIT BREAKER ENABLED!!!No Response From Student Service at this moment. Service will be back shortly - Thu Nov 12 11:36:39 IST 2020

Hystrix Dashboard
http://localhost:9098/hystrix  if you put the url to watch in dashboar you can see stats - http://localhost:9098/hystrix.stream

Streaming data of service invocation from hystrix is shown here
http://localhost:9098/hystrix.stream

http://localhost:9098/getSchoolDetails/abcschool

Local student service setup
E:\build_complete_microservices\spring-hystrix-student-service

directly hit student service
http://localhost:8098/getStudentDetailsForSchool/abcschool