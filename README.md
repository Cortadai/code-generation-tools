# 🔨 Code Generation Tools

6 Maven projects demonstrating automatic code generation from various schema formats and APIs.

## 📚 Projects List

### JSON ↔ Java Bidirectional

- **[json2Java](https://github.com/Cortadai/json2Java)**
  Generate Java POJOs from JSON schemas
  - Plugin: `jsonschema2pojo`
  - Input: JSON schemas → Output: Java classes with Jackson annotations
  - Use case: API contracts, data validation, rapid prototyping

- **[java2Json](https://github.com/Cortadai/java2Json)**
  Generate JSON schemas from Java classes
  - Plugin: Custom JSON schema generator
  - Input: Java classes → Output: JSON schema definitions
  - Use case: API documentation, contract-first development

### XML ↔ Java Bidirectional

- **[xsd2Java](https://github.com/Cortadai/xsd2Java)**
  Generate Java classes from XML Schema Definition
  - Plugin: `jaxb2-maven-plugin`
  - Input: XSD files → Output: Java JAXB-annotated classes
  - Use case: SOAP services, XML processing, legacy system integration
  - Technology: JAXB (Java Architecture for XML Binding)

- **[java2XSD](https://github.com/Cortadai/java2XSD)**
  Generate XSD schemas from Java classes
  - Plugin: JAXB schema generation
  - Input: Java classes → Output: XSD definitions
  - Use case: Web service contracts, XML validation, enterprise integration

### WSDL & OpenAPI → Java

- **[wsdl2Java](https://github.com/Cortadai/wsdl2Java)**
  Generate Java SOAP client code from WSDL
  - Plugin: `cxf-codegen-plugin` (Apache CXF)
  - Input: WSDL file → Output: Java SOAP client classes
  - Use case: SOAP service consumption, legacy system integration
  - Example: NumberConversion web service client

- **[swagger2Java](https://github.com/Cortadai/swagger2Java)**
  Generate Java code from Swagger/OpenAPI specifications
  - Plugin: `swagger-codegen-maven-plugin`
  - Input: Swagger/OpenAPI specs → Output: Java REST client code
  - Use case: API-first development, REST client generation, SDK generation
  - Example: Petstore API client generation

---

## 🔄 Transformation Diagram

```
JSON Schema ──json2Java──→ Java Classes (POJOs)
                              ↕
                           java2Json
                              ↓
                         JSON Schema

XSD Schema ───xsd2Java───→ Java Classes (JAXB)
                              ↕
                           java2XSD
                              ↓
                           XSD Schema

WSDL Schema ──wsdl2Java──→ Java SOAP Client
                         (Apache CXF)

OpenAPI/Swagger swagger2Java→ Java REST Client
                             (Swagger Codegen)
```

---

## 🛠️ Technologies Used

**Build Tool:**
- Maven 3.x+

**Code Generation Plugins:**
- `jsonschema2pojo-maven-plugin` - JSON to Java
- `jaxb2-maven-plugin` - XSD ↔ Java (JAXB)
- `cxf-codegen-plugin` - WSDL to Java (Apache CXF)
- `swagger-codegen-maven-plugin` - Swagger/OpenAPI to Java

**Data Binding & Processing:**
- JAXB (Java Architecture for XML Binding)
- Jackson (JSON processing)
- Apache CXF (SOAP/Web Services)

**Java Version:**
- Java 11+ (JAXB requires explicit dependency as it was removed from JDK 11+)

---

## 📊 Comparison Table

| Project | Source Format | Output | Use Case | Plugin |
|---------|---------------|--------|----------|--------|
| **json2Java** | JSON Schema | Java POJOs | REST APIs, data models | jsonschema2pojo |
| **java2Json** | Java Classes | JSON Schema | API documentation | Custom |
| **xsd2Java** | XSD (XML Schema) | Java (JAXB) | SOAP, XML processing | jaxb2 |
| **java2XSD** | Java Classes | XSD | Web services, XML validation | jaxb2 |
| **wsdl2Java** | WSDL | Java SOAP Client | Legacy SOAP services | cxf-codegen |
| **swagger2Java** | Swagger/OpenAPI | Java REST Client | Modern REST APIs | swagger-codegen |

---

## 🚀 Quick Start

### Prerequisites
```bash
Java 11+
Maven 3.6+
```

### Clone and build any project
```bash
git clone https://github.com/Cortadai/json2Java.git
cd json2Java
mvn clean compile
```

Generated code typically appears in:
```
target/generated-sources/
```

---

## 💡 Use Cases by Project

### **json2Java** - REST API Development
- Contract-first API design
- Rapid POJO generation from API specs
- Mock data generation
- Validation contract enforcement

### **java2Json** - API Documentation
- Generate JSON schemas for documentation
- Create OpenAPI/Swagger specs from code
- Contract validation
- Consumer/producer alignment

### **xsd2Java** - Enterprise Integration
- Legacy system integration
- SOAP service implementation
- XML validation
- EDI/B2B document processing

### **java2XSD** - Web Service Contracts
- SOAP service definition
- XML contract specification
- Legacy system integration
- Data exchange standards

### **wsdl2Java** - SOAP Client Generation
- Legacy system integration
- SOAP service consumption
- Automatic client stub generation
- Type-safe SOAP calls

### **swagger2Java** - REST Client Generation
- SDK generation from API specs
- Type-safe REST clients
- API-first development
- Microservices integration

---

## 🎯 Learning Path

### Foundation: Understanding Code Generation
1. Start with **json2Java** - Simplest bidirectional example
2. Learn **java2Json** - Reverse direction
3. Understand the Maven plugin ecosystem

### XML & Enterprise
4. Move to **xsd2Java** - JAXB binding
5. Reverse with **java2XSD** - Schema generation
6. Understand enterprise XML standards

### Web Services
7. **wsdl2Java** - SOAP/legacy systems
8. **swagger2Java** - Modern REST APIs

### Mastery
- Combine multiple generators in a single Maven build
- Automate schema validation
- CI/CD integration of code generation

---

## 🔗 Integration Examples

### Single Maven Project with Multiple Generators
```xml
<build>
  <plugins>
    <!-- JSON Generation -->
    <plugin>
      <groupId>org.jsonschema2pojo</groupId>
      <artifactId>jsonschema2pojo-maven-plugin</artifactId>
      ...
    </plugin>
    
    <!-- JAXB/XSD Generation -->
    <plugin>
      <groupId>org.codehaus.mojo</groupId>
      <artifactId>jaxb2-maven-plugin</artifactId>
      ...
    </plugin>
    
    <!-- CXF/WSDL Generation -->
    <plugin>
      <groupId>org.apache.cxf</groupId>
      <artifactId>cxf-codegen-plugin</artifactId>
      ...
    </plugin>
  </plugins>
</build>
```

### Maven Build Execution
```bash
mvn clean compile
# All generators run in sequence
# Code appears in target/generated-sources/
```

---

## 📝 File Structure Pattern

All projects follow a consistent Maven structure:

```
code-generation-project/
├── pom.xml
│   └── Plugins configuration
├── src/
│   ├── main/
│   │   ├── java/        (if custom code)
│   │   └── resources/   (schemas/specs)
│   │       ├── schemas/
│   │       ├── wsdl/
│   │       └── openapi/
│   └── test/
└── target/
    └── generated-sources/  (Generated code here)
        └── org.example/
```

---

## ⚙️ Maven Plugins Reference

### jsonschema2pojo-maven-plugin
```xml
<plugin>
  <groupId>org.jsonschema2pojo</groupId>
  <artifactId>jsonschema2pojo-maven-plugin</artifactId>
  <version>1.1.1</version>
  <configuration>
    <sourceDirectory>src/main/resources/schemas</sourceDirectory>
    <outputDirectory>target/generated-sources</outputDirectory>
    <targetPackage>org.example.model</targetPackage>
  </configuration>
  <executions>
    <execution>
      <goals>
        <goal>generate</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

### jaxb2-maven-plugin
```xml
<plugin>
  <groupId>org.codehaus.mojo</groupId>
  <artifactId>jaxb2-maven-plugin</artifactId>
  <version>2.5.0</version>
  <executions>
    <execution>
      <goals>
        <goal>xjc</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

### cxf-codegen-plugin
```xml
<plugin>
  <groupId>org.apache.cxf</groupId>
  <artifactId>cxf-codegen-plugin</artifactId>
  <version>3.5.0</version>
  <executions>
    <execution>
      <id>generate-sources</id>
      <phase>generate-sources</phase>
      <configuration>
        <sourceRoot>target/generated-sources</sourceRoot>
        <wsdlOptions>
          <wsdlOption>
            <wsdl>src/main/resources/wsdl/service.wsdl</wsdl>
          </wsdlOption>
        </wsdlOptions>
      </configuration>
      <goals>
        <goal>wsdl2java</goal>
      </goals>
    </execution>
  </executions>
</plugin>
```

### swagger-codegen-maven-plugin
```xml
<plugin>
  <groupId>io.swagger.codegen.v3</groupId>
  <artifactId>swagger-codegen-maven-plugin</artifactId>
  <version>3.0.34</version>
  <executions>
    <execution>
      <goals>
        <goal>generate</goal>
      </goals>
      <configuration>
        <inputSpec>src/main/resources/openapi.yaml</inputSpec>
        <language>java</language>
        <output>target/generated-sources</output>
      </configuration>
    </execution>
  </executions>
</plugin>
```

---

## ✅ Best Practices

### 1. Keep Generated Code Separate
```
src/main/generated/   ← Generated code (read-only)
src/main/java/        ← Hand-written code
```

### 2. Automate in CI/CD
```yaml
# GitHub Actions example
- name: Generate Code
  run: mvn clean compile
```

### 3. Version Control
- ✅ Commit `pom.xml` with plugin config
- ⚠️ Don't commit generated code (add to `.gitignore`)
- ✅ Commit source schemas (XSD, WSDL, etc.)

### 4. Documentation
- Document which plugin generates what
- Keep schema/spec files updated
- Note expected output directory

### 5. Regeneration
- Safe to regenerate anytime
- Use Maven phases: `generate-sources`, `generate-resources`
- Part of `clean compile` lifecycle

---

## 🎓 Learning Outcomes

After exploring this collection, you'll understand:

- ✅ Code generation benefits and tradeoffs
- ✅ Maven plugin ecosystem
- ✅ Schema-first development approaches
- ✅ Contract-driven development
- ✅ JAXB for XML/Java binding
- ✅ SOAP client generation (legacy systems)
- ✅ REST client generation (modern APIs)
- ✅ JSON schema validation and generation
- ✅ Automated code generation in CI/CD
- ✅ Enterprise integration patterns

---

## 🔗 Related Technologies

### Schema Languages
- **JSON Schema** - JSON data validation
- **XSD (XML Schema)** - XML data validation
- **WSDL** - SOAP service description
- **OpenAPI/Swagger** - REST API description

### Processing Frameworks
- **JAXB** - XML↔Java binding (Jakarta EE)
- **Jackson** - JSON processing (Java standard)
- **Apache CXF** - SOAP/WS framework

### Related Collections
- [Angular Learning Projects](https://github.com/Cortadai/angular-learning) - Frontend code generation
- [Spring Boot Learning](https://github.com/Cortadai) - Backend services
- [Microservices Architecture](https://github.com/Cortadai) - Service contracts

---

## 📊 Project Stats

| Metric | Value |
|--------|-------|
| **Total Projects** | 6 |
| **Build Tool** | Maven |
| **Java Version** | 11+ |
| **Learning Level** | Intermediate |
| **Focus** | Code Generation Automation |

---

## 🏷️ Topics Applied

All projects tagged with:
- `#code-generation` - Automatic code generation
- `#learning` - Learning material
- `#education` - Educational content
- `#tutorial` - Tutorial style
- `#automation` - Build automation
- `#maven` - Maven build tool

Hub project (`code-generation-tools`) also tagged with:
- `#collection` - Recopilatory hub
- `#tools` - Development tools

---

## 💡 Key Takeaway

Code generation bridges the gap between:
- **Contracts** (schemas, specs) ← Source of truth
- **Implementation** (Java code) ← Generated artifact

This approach ensures:
- ✅ Type safety
- ✅ Contract compliance
- ✅ Rapid development
- ✅ Less manual coding
- ✅ Consistency across teams

---

## 📬 Notes

These projects were created as learning examples to understand various code generation approaches in the Maven ecosystem.

Explore how different schema formats (JSON, XSD, WSDL, OpenAPI) can automatically generate production-ready Java code.

*Last updated: November 2025*
