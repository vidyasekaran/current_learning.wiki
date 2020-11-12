https://howtodoinjava.com/spring-cloud/consul-service-registration-discovery/

E:\build_complete_microservices\spring-cloud-consul-school
direct service hit
http://localhost:9098/getStudentDetailsForSchool/abcschool


E:\build_complete_microservices\spring-cloud-consul-student
service hit via consul
http://localhost:8098/getSchoolDetails/abcschool

NOTE: when i hit below url getting java.lang.IllegalStateException: No instances available for student
http://localhost:8098/getSchoolDetails/abcschool