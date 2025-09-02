# Setup & Running Instructions for the KMKM System

This guide provides detailed, step-by-step instructions to get the complete KMKM multi-agent system running locally on your machine.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Java JDK 21+**
*   **Apache Maven**
*   **Git**
*   A **Descope** Account (for authentication credentials)
*   A **Google AI Studio** Account (for the Gemini API key)

## Step 1: Clone the Repository (with Submodules)

This project uses Git submodules to manage its microservices. You must use the `--recurse-submodules` flag when cloning to pull all the necessary code.

```bash
git clone --recurse-submodules https://github.com/Siddhu2502/Hackathon.git
cd Hackathon
```

> **Note:** If you have already cloned the repository without this flag, you can fetch the submodules by running: `git submodule update --init --recursive`

## Step 2: Configure Credentials for Each Service

Each microservice has its own `application.properties` file where you must insert your secret credentials. You will need to edit five files in total.

---

### **A. `clientDome` Configuration**

Navigate to `clientDome/src/main/resources/application.properties` and replace the placeholder values:

```properties
# ... other properties ...

spring.application.name=clientdome
server.port = 8011

spring.security.user.name=admin
spring.security.user.password=<Password>

descope.project-id=<PROJECT-ID>


spring.security.oauth2.client.registration.descope-m2m.provider=descope-provider
spring.security.oauth2.client.registration.descope-m2m.client-id=<CLIENT-ID>
spring.security.oauth2.client.registration.descope-m2m.client-secret=<CLIENT-SECRET>
spring.security.oauth2.client.registration.descope-m2m.authorization-grant-type=client_credentials
spring.security.oauth2.client.registration.descope-m2m.scope=doc:extract:aadhaar

spring.security.oauth2.client.provider.descope-provider.token-uri=https://api.descope.com/oauth2/v1/apps/token
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://api.descope.com/v1/apps/<PROJECT-ID>

# ===============================================
# Specialist Dome Service URLs
# ===============================================
service.url.aadhardome=http://localhost:8081/extract
service.url.pandome=http://localhost:8082/extract
service.url.sheetdome=http://localhost:8083/extract
service.url.facedome=http://localhost:8084/analyze
service.url.validatordome=http://localhost:8085/validate

gemini.api.key=${GOOGLE_API_KEY}
gemini.model.name=gemini-2.5-flash

server.servlet.session.persistent=false
```

---

### **B. `aadharDome`, `panDome`, `marksheetDome`, and `validatorDome` Configuration**

These four specialist agents each need your Google Gemini API key. You must edit the `application.properties` file in each of these submodules.

**For each of the following files:**
*   `aadharDome/src/main/resources/application.properties`
*   `panDome/src/main/resources/application.properties`
*   `marksheetDome/src/main/resources/application.properties`
*   `validatorDome/src/main/resources/application.properties`

**Find and replace this line:**

```properties
gemini.api.key=<YOUR_GOOGLE_API_KEY>
```

---

## Step 3: Build All Microservices

From the **root `Hackathon` directory**, you can build all projects with the following commands.

```bash
# Build aadharDome
(cd aadharDome && mvn clean install)

# Build panDome
(cd panDome && mvn clean install)

# Build marksheetDome
(cd marksheetDome && mvn clean install)

# Build validatorDome
(cd validatorDome && mvn clean install)

# Build clientDome
(cd clientDome && mvn clean install)
```

## Step 4: Run the System

You must start all five applications. It is recommended to start the specialist agents first, followed by the client orchestrator. Open a new terminal for each command.

**Navigate into each submodule directory to run its executable `.jar` file.**

1.  **Terminal 1: Start `aadharDome` (Port 8012)**
    ```bash
    cd aadharDome
    java -jar target/*.jar
    ```

2.  **Terminal 2: Start `panDome` (Port 8013)**
    ```bash
    cd panDome
    java -jar target/*.jar
    ```

3.  **Terminal 3: Start `marksheetDome` (Port 8014)**
    ```bash
    cd marksheetDome
    java -jar target/*.jar
    ```

4.  **Terminal 4: Start `validatorDome` (Port 8016)**
    ```bash
    cd validatorDome
    java -jar target/*.jar
    ```

5.  **Terminal 5: Start `clientDome` (Port 8011)**
    ```bash
    cd clientDome
    java -jar target/*.jar
    ```

## Step 5: Access the Application

> **NOTE**: You may be redirected at first to `http://localhost:8011/login` 
> 
> **please go to the login page at** `http://localhost:8011/loginsignup`

Once all services are running, you can access the KMKM system:

*   **Main Application:** Open your web browser to `http://localhost:8011`
*   **H2 Database Console (for `validatorDome`):** To see the persisted user data, navigate to `http://localhost:8016/h2-console`
    *   **JDBC URL:** `jdbc:h2:mem:kycdb`
    *   **User Name:** `sa`
    *   **Password:** `password`

You are now ready to run the full end-to-end KYC verification flow!