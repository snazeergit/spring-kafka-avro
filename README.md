# spring-kafka-avro

1. Please run the below cmd to run the docker-compose.yml file before starting this application.

```bash
  docker compose down
  docker compose up -d
```

2. Run Spring Boot application.

```bash
  mvn clean install
  mvn spring-boot:run
```

3. Publish the message.

```bash
   curl --location 'http://localhost:8181/events' \
   --header 'Content-Type: application/json' \
   --data-raw '{
       "id":"AS1232K",
       "firstName":"Syed",
       "middleName":"",
       "lastName":"Nazeer",
       "emailId":"snazeer@vmware.com",
       "dob":"18/01/1991",
       "age":36
   }'
```

4. Now stop the Spring Boot application.
Now remove the fields from **employee.avsc**  
    **middleName**,
    **dob**,
    **age**  
modify the **emailId** to **email**
Now run only Step-2 and then publish the message using cmd see the generated schema file and compare the old(Version-1) and new(Version-2) version files.

```bash
   curl --location 'http://localhost:8181/events' \
   --header 'Content-Type: application/json' \
   --data-raw '{
       "id":"AS1232K",
       "firstName":"Syed",
       "lastName":"Nazeer",
       "email":"snazeer@vmware.com"
   }'
```

5. Stop all running containers.

```bash
docker stop broker control-center kafka-tools schema-registry zookeeper
```
