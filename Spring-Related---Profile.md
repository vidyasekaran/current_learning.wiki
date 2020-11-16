
Spring profile  - we can think of profile as a preset of config values go together in
a group to form a profile.

In spring boot project create "application-test.yml"  or "application-qa.yml"

my:
 greeting: helloworld from application-test

In application.yml - specify the profile name which is property file name "application"   -test, or -qaand you see that profile specific result

spring.profiles.active: test
spring.profiles.active: qa

