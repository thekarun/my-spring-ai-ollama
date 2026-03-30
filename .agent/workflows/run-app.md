---
description: Build and run the Spring AI application in the background
---

This workflow automates the process of building the project and starting the JAR file in the background.

1. Build the application using Maven.
// turbo
```powershell
mvn clean package -DskipTests
```

2. Navigate to the target directory.
```powershell
cd target
```

3. Start the application in the background.
// turbo
```powershell
java -jar .\ollama-spring-ai-0.0.1-SNAPSHOT.jar
```

4. Verify the logs to ensure it started correctly.
```powershell
# Use command_status to check the output of the process if needed
```
