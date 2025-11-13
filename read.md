# MuleSoft API Migration Guide: HTTP Listeners to APIKit Router

This document provides a comprehensive step-by-step guide for migrating a MuleSoft application from multiple HTTP listeners to a single APIKit router, along with code quality improvements and logging enhancements.

## Table of Contents

1. [Discover HTTP Listeners and Generate RAML](#1-discover-http-listeners-and-generate-raml)
2. [Replace Multiple HTTP Listeners with APIKit Router](#2-replace-multiple-http-listeners-with-apikit-router)
3. [Reformatting & Documentation](#3-reformatting--documentation)
4. [Add Single-Line Comments](#4-add-single-line-comments)
5. [Update JSON Logger Configuration](#5-update-json-logger-configuration)
6. [Update Logging Comments and Messages](#6-update-logging-comments-and-messages)
7. [Externalize DataWeave Code](#7-externalize-dataweave-code)
8. [Update Component Names Based on Operations](#8-update-component-names-based-on-operations)
9. [Update log4j2.xml Configuration](#9-update-log4j2xml-configuration)

---

## 1. Discover HTTP Listeners and Generate RAML

### Objective
Inspect all HTTP Listeners and Routers in `src/main/mule` to collect endpoint information and generate a RAML 1.0 specification.

### Steps

1. **Search for all HTTP listeners in the codebase:**
   ```bash
   grep -r "http:listener" src/main/mule/
   ```

2. **Collect the following information for each listener:**
   - Listener path(s) and host/port (if declared)
   - HTTP method (GET/POST/PUT/DELETE/...)
   - Content types (e.g., `application/json`)
   - Any inline comments or documentation

3. **Create a RAML 1.0 file** (`src/main/resources/api/ops-process-api.raml`) with:
   ```yaml
   #%RAML 1.0
   title: <API Title>
   version: 1.0.0
   baseUri: http://{host}:{port}/<basePath>
   protocols: [HTTPS]
   
   /<endpoint-path>:
     <method>:
       description: <description from comments/documentation>
       body:
         application/json:
           example: |
             <example payload if available>
   ```

4. **Document assumptions** in `MIGRATION_NOTES.md`:
   - Any guesses made about endpoint behavior
   - Missing documentation filled in
   - Content type assumptions

5. **Validate RAML:**
   - Use RAML validator tools or manual review
   - Ensure RAML is valid and compatible with APIKit

---

## 2. Replace Multiple HTTP Listeners with APIKit Router

### Objective
Create a single APIKit router flow and migrate all existing HTTP listener-based flows to APIKit-routed flows.

### Steps

1. **Add APIKit dependency to `pom.xml`:**
   ```xml
   <dependency>
       <groupId>org.mule.modules</groupId>
       <artifactId>mule-apikit-module</artifactId>
       <version>1.11.7</version>
       <classifier>mule-plugin</classifier>
   </dependency>
   ```

2. **Add APIKit namespaces to `global.xml`:**
   ```xml
   xmlns:api="http://www.mulesoft.org/schema/mule/apikit"
   xmlns:apikit="http://www.mulesoft.org/schema/mule/mule-apikit"
   ```
   Add to `xsi:schemaLocation`:
   ```xml
   http://www.mulesoft.org/schema/mule/apikit http://www.mulesoft.org/schema/mule/apikit/current/mule-apikit.xsd
   http://www.mulesoft.org/schema/mule/mule-apikit http://www.mulesoft.org/schema/mule/mule-apikit/current/mule-apikit.xsd
   ```

3. **Add APIKit configuration in `global.xml`:**
   ```xml
   <apikit:config name="ops-process-api-config"
       raml="api/ops-process-api.raml"
       doc:name="APIkit Configuration"
       doc:id="apikit-config-ops-process-api"
       outboundHeadersMapName="outboundHeadersMapName"
       httpStatusVarName="httpStatus" />
   ```

4. **Create APIKit router flow in `global.xml`:**
   ```xml
   <flow name="apikit-router-flow" doc:id="apikit-router-flow"
       doc:description="Main APIKit router flow that receives all HTTP requests and routes them to appropriate flows based on RAML specification">
       <http:listener doc:name="Listener"
           doc:id="apikit-listener"
           config-ref="HTTP_Listener_config"
           path="/*">
           <http:response>
               <http:body><![CDATA[#[output application/json --- payload]]]></http:body>
           </http:response>
           <http:error-response>
               <http:body><![CDATA[#[output application/json 
   ---
   {
     status : "Error",
     message: error.description
   }]]]></http:body>
           </http:error-response>
       </http:listener>
       <apikit:router doc:name="APIkit Router"
           doc:id="670b5d2f-f5e3-4555-bebb-8d1316323e3a"
           config-ref="ops-process-api-config" />
   </flow>
   ```

5. **For each original listener endpoint:**
   - Remove the `<http:listener>` element from the flow
   - Rename the flow to match APIKit convention: `<method>:\<path>:<content-type>:<config-name>`
     - Example: `post:\account:application\json:ops-process-api-config`
     - **Important:** Use backslashes (`\`) as separators, not forward slashes
   - Ensure the flow name matches the RAML resource definition

6. **Handle flows with multiple HTTP methods:**
   - Split flows that handle multiple methods (e.g., POST and DELETE) using a `choice` router
   - Create separate flows for each method:
     - `post:\<path>:application\json:<config-name>`
     - `delete:\<path>:application\json:<config-name>`


7. **Update RAML `baseUri`:**
   - Include the `basePath` from HTTP listener configuration
   - Example: `baseUri: http://localhost:8081/prc/ops`

8. **Test:**
   - Run `mvn package` to ensure compilation succeeds
   - Verify all endpoints still function correctly

---

## 3. Reformatting & Documentation

### Objective
Reformat all XML files to a consistent style and add documentation.

### Steps

1. **Apply consistent formatting:**
   - Use **2-space indent** (or 4-space, but be consistent)
   - **One attribute per line** for readability (except `doc:id` and `doc:name` may remain on same line if short)
   - Example:
     ```xml
     <flow
         name="example-flow"
         doc:id="example-id"
         doc:description="Example flow description">
     ```

2. **Add `doc:description` to all flows and connectors:**
   - Add a short one-sentence description explaining their purpose
   - Migrate original developer comments to `doc:description`
   - Example:
     ```xml
     <flow name="accountFlow"
         doc:description="Creates or updates account records in OPS system from GOLS Hotel__c data">
     ```

3. **Add TODO comments where behavior is inferred:**
   - Use format: `TODO: <description> - See MIGRATION_NOTES.md`
   - Example:
     ```xml
     <doc:description="TODO: Behavior inferred from code - See MIGRATION_NOTES.md">
     ```

4. **Preserve element order:**
   - Do not change element order if it affects runtime semantics
   - Only reformat whitespace and ordering that does not change logic

---

## 4. Add Single-Line Comments

### Objective
Add single-line XML comments for each component and flow to improve readability.

### Steps

1. **Add comments for all flows:**
   ```xml
   <!-- POST Account Flow: Creates or updates account records in OPS system -->
   <flow name="post:\account:application\json:ops-process-api-config">
   ```

2. **Add comments for all components:**
   ```xml
   <!-- Set Variable: Sets objectName variable to "account" for account operations -->
   <set-variable value="account" doc:name="objectName" variableName="objectName" />
   
   <!-- Transform: Looks up account details and creates account record request -->
   <ee:transform doc:name="Upsert account in OPS">
   ```

3. **Comment format:**
   - Start with component type (e.g., "Set Variable:", "Transform:", "Logger:")
   - Follow with a brief description of what the component does
   - Be concise but descriptive

---

## 5. Update JSON Logger Configuration

### Objective
Update JSON logger imports and function calls to use the correct module, and configure categories appropriately.

### Steps

1. **Add `category` attribute to all JSON loggers:**
   - `CONNECTOR_CALL` - For external API calls
   - `BUSINESS_OPERATION` - For business logic operations
   - `DATA_TRANSFORM` - For data transformation operations
   - Example:
     ```xml
     <json-logger:logger
         category="CONNECTOR_CALL"
         tracePoint="AFTER_REQUEST">
     ```

2. **Selectively include `vars` and `attributes` in JSON logger content:**
   - Include `attributes` only for HTTP request loggers (where attributes are relevant)
   - Include `vars` only where variables are set and relevant (e.g., `objectName`)
   - For `START` tracePoints, only include `payload` (before `objectName` is set)

3. **Remove trailing commas** from JSON logger content to ensure valid JSON

4. **Example JSON logger content:**
   ```xml
   <json-logger:content><![CDATA[#[import modules::JSONLoggerModule output application/json ---
   {
     payload: JSONLoggerModule::stringifyNonJSON(payload),
     vars: {
       objectName: vars.objectName default null
     }
   }]]]></json-logger:content>
   ```

---

## 6. Update Logging Comments and Messages

### Objective
Make logging comments and messages more descriptive and meaningful.

### Steps

1. **Update XML comments for loggers:**
   - Be specific about what is being logged
   - Include context (e.g., "before transformation", "after external call")
   - Example:
     ```xml
     <!-- Logger: Logs incoming account creation/update request payload from GOLS hotels -->
     ```

2. **Update `message` attribute in JSON loggers:**
   - Make messages descriptive and contextual
   - Include what data is being logged and when
   - Example:
     ```xml
     message="Account creation/update request received from GOLS hotels - logging request payload"
     ```

3. **Message format guidelines:**
   - Start with the operation/event (e.g., "Account creation/update request received")
   - Add context (e.g., "from GOLS hotels")
   - Specify what's being logged (e.g., "logging request payload and objectName")

---

## 7. Externalize DataWeave Code

### Objective
Move inline DataWeave expressions longer than 6 lines to separate `.dwl` files for better organization and reusability.

### Steps

1. **Create directory structure:**
   ```bash
   mkdir -p src/main/resources/dwls
   ```

2. **Identify transforms to externalize:**
   - All `<transform>` or `<ee:transform>` elements with inline DataWeave longer than 6 lines
   - Any complex logic that would benefit from separation

3. **For each transform to externalize:**
   - Create a new `.dwl` file: `src/main/resources/dwls/<flow-name>-<operation>.dwl`
   - Example: `src/main/resources/dwls/account-upsert.dwl`
   - Start with:
     ```dwl
     %dw 2.0
     import dwls::modules
     import modules::JSONLoggerModule
     
     // Define transactionId locally if needed
     var transactionId = attributes.headers.transactionid default uuid()
     ```
   - Copy the DataWeave expression from the transform
   - Update function calls to use `modules::` prefix

4. **Update XML to reference external DWL:**
   ```xml
   <ee:transform doc:name="Upsert account in OPS" doc:id="...">
       <ee:message>
           <ee:set-payload resource="dwl/account-upsert.dwl" />
       </ee:message>
   </ee:transform>
   ```

5. **Note:** `<ee:set-variable>` does NOT support the `resource` attribute - keep variable-setting transforms inline

---

## 8. Update Component Names Based on Operations

### Objective
Ensure all component `doc:name` attributes clearly describe the operation they perform.

### Steps

1. **Review all transform components:**
   - Look for generic names like "Transform Message", "setPayload", "create/update", "delete", "Upsert"
   - Update to be operation-specific

2. **Naming conventions:**
   - **Create/Update operations:** `Create/update <entity> in <system>`
     - Example: `Create/update compliance in OPS`
   - **Delete operations:** `Prepare <entity> deletion payload` or `Delete <entity> in <system>`
     - Example: `Prepare compliance deletion payload`
   - **Update operations:** `Update <entity> <specific-details>`
     - Example: `Update account contract details`
   - **Upsert operations:** `Upsert <entity> in <system>`
     - Example: `Upsert IHG Company in OPS`
   - **API calls:** `Call <system> <operation> API for <entity>`
     - Example: `Call OPS update API for account contract sync`
   - **Payload setting:** `Set payload for <entity> <operation> lookup`
     - Example: `Set payload for account key dates lookup`
   - **Aggregation:** `Aggregate parallel processing results`
   - **Data retrieval:** `Get all <entity> for <parent-entity>`
     - Example: `Get all contact roles for contact`

3. **Examples of updates:**
   - `"Transform Message"` → `"Create error log transaction in OPS"`
   - `"setPayload"` → `"Set payload for account key dates lookup"`
   - `"lookup Update system API"` → `"Call OPS update API for account contract sync"`
   - `"Upsert"` → `"Upsert IHG Company in OPS"`
   - `"create/update"` → `"Create/update compliance in OPS"`
   - `"delete"` → `"Prepare compliance deletion payload"`
   - `"GET ALL THE RECORDS"` → `"Get all contact roles for contact"`
   - `"update only"` → `"Update IHG Person record"`

---

## 9. Update log4j2.xml Configuration

### Objective
Configure log4j2 to include MDC values for correlationId and api.name, and properly handle JSON logger outputs.

### Steps

1. **Update pattern layout** to include MDC values:
   ```xml
   <PatternLayout pattern="%d{ISO8601} [%t] [%X{api.name}] [%X{correlationId}] %-5p %c - %m%n"/>
   ```

2. **Add Console appender:**
   ```xml
   <Console name="console" target="SYSTEM_OUT">
       <PatternLayout pattern="%d{ISO8601} [%t] [%X{api.name}] [%X{correlationId}] %-5p %c - %m%n"/>
   </Console>
   ```

3. **Update RollingFile appender** with the same pattern:
   ```xml
   <RollingFile name="file" 
                fileName="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api.log"
                filePattern="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-%i.log">
       <PatternLayout pattern="%d{ISO8601} [%t] [%X{api.name}] [%X{correlationId}] %-5p %c - %m%n"/>
       <SizeBasedTriggeringPolicy size="10 MB"/>
       <DefaultRolloverStrategy max="10"/>
   </RollingFile>
   ```

4. **Add JSON logger appender** (forwards JSON logs without additional escaping):
   ```xml
   <RollingFile name="json-logger" 
                fileName="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-json.log"
                filePattern="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-json-%i.log">
       <!-- Use message-only pattern for JSON logs to avoid escaping/duplication -->
       <!-- JSON logger already includes correlationId in its content, so we don't duplicate it here -->
       <PatternLayout pattern="%m%n"/>
       <SizeBasedTriggeringPolicy size="10 MB"/>
       <DefaultRolloverStrategy max="10"/>
   </RollingFile>
   ```

5. **Configure JSON logger routing:**
   ```xml
   <AsyncLogger name="com.mulesoft.mule.runtime.module.jsonlogger" level="INFO" additivity="false">
       <AppenderRef ref="json-logger"/>
   </AsyncLogger>
   ```

6. **Update root logger** to include console:
   ```xml
   <AsyncRoot level="INFO">
       <AppenderRef ref="console"/>
       <AppenderRef ref="file"/>
   </AsyncRoot>
   ```

7. **Set MDC value for api.name** in the APIKit router flow (optional - can be done via Java component or logger):
   ```xml
   <!-- Set Variable: Sets MDC value for api.name using Java expression -->
   <set-variable 
       value='#[org.slf4j.MDC.put("api.name", "OPS Process API"); "OPS Process API"]'
       doc:name="Set MDC api.name" 
       doc:id="set-mdc-api-name"
       variableName="apiName" />
   ```
   **Note:** Alternatively, use a Java component or logger component to set MDC values.

### Complete log4j2.xml Example

```xml
<?xml version="1.0" encoding="utf-8"?>
<Configuration>
    <Appenders>
        <!-- Console Appender: Outputs logs to console with MDC values -->
        <Console name="console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{ISO8601} [%t] [%X{api.name}] [%X{correlationId}] %-5p %c - %m%n"/>
        </Console>

        <!-- RollingFile Appender: Outputs logs to file with rotation based on size -->
        <RollingFile name="file" 
                     fileName="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api.log"
                     filePattern="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-%i.log">
            <PatternLayout pattern="%d{ISO8601} [%t] [%X{api.name}] [%X{correlationId}] %-5p %c - %m%n"/>
            <SizeBasedTriggeringPolicy size="10 MB"/>
            <DefaultRolloverStrategy max="10"/>
        </RollingFile>

        <!-- JSON Logger Appender: Forwards JSON logs from JSON logger without additional escaping -->
        <RollingFile name="json-logger" 
                     fileName="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-json.log"
                     filePattern="${sys:mule.home}${sys:file.separator}logs${sys:file.separator}ops-process-api-json-%i.log">
            <PatternLayout pattern="%m%n"/>
            <SizeBasedTriggeringPolicy size="10 MB"/>
            <DefaultRolloverStrategy max="10"/>
        </RollingFile>
    </Appenders>

    <Loggers>
        <!-- JSON Logger: Routes JSON logger output to dedicated JSON log file -->
        <AsyncLogger name="com.mulesoft.mule.runtime.module.jsonlogger" level="INFO" additivity="false">
            <AppenderRef ref="json-logger"/>
        </AsyncLogger>

        <!-- Http Logger shows wire traffic on DEBUG -->
        <AsyncLogger name="org.mule.service.http" level="WARN"/>
        <AsyncLogger name="org.mule.extension.http" level="WARN"/>

        <!-- Mule logger -->
        <AsyncLogger name="org.mule.runtime.core.internal.processor.LoggerMessageProcessor" level="INFO"/>

        <!-- Root Logger: Routes all other logs to both console and file -->
        <AsyncRoot level="INFO">
            <AppenderRef ref="console"/>
            <AppenderRef ref="file"/>
        </AsyncRoot>
    </Loggers>
</Configuration>
```

---

## Quick Reference Checklist

- [ ] Discover all HTTP listeners and generate RAML
- [ ] Add APIKit dependency to pom.xml
- [ ] Create APIKit configuration and router flow
- [ ] Rename all flows to APIKit convention (using backslashes)
- [ ] Split flows with multiple HTTP methods
- [ ] Convert internal flows to subflows
- [ ] Reformat all XML (2-space indent, one attribute per line)
- [ ] Add doc:description to all flows and connectors
- [ ] Add single-line comments to all components
- [ ] Update JSON logger imports and function calls
- [ ] Add category attributes to JSON loggers
- [ ] Update logging comments and messages
- [ ] Externalize DataWeave transforms longer than 6 lines
- [ ] Update component names to be operation-specific
- [ ] Update log4j2.xml with MDC pattern
- [ ] Add Console and RollingFile appenders
- [ ] Configure JSON logger appender
- [ ] Set MDC value for api.name in router flow
- [ ] Test with `mvn package`
- [ ] Verify all endpoints still function correctly

---

## Notes

- **Flow naming convention:** Use backslashes (`\`) as separators: `<method>:\<path>:<content-type>:<config-name>`
- **MDC correlationId:** Automatically set by Mule runtime
- **MDC api.name:** Must be set manually in the flow
- **JSON logger:** Already includes correlationId in content - don't duplicate in log4j2 pattern
- **DataWeave externalization:** Only for `<ee:transform>` with `<ee:set-payload>` - not for `<ee:set-variable>`

---

## Version History

- **v1.0** - Initial migration guide based on OPS Process API migration

