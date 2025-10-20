## 🧩 Estrutura do Projeto

e2e-commerce-automation/
├── src/
│ ├── main/
│ │ └── java/
│ │ └── br/com/e2ecommerce/core/ # Configurações base do projeto
│ └── test/
│ └── java/
│ ├── br/com/e2ecommerce/pages/ # Page Objects (mapeamento de elementos)
│ ├── br/com/e2ecommerce/tests/ # Casos de teste com JUnit 5
│ └── br/com/e2ecommerce/utils/ # Classes utilitárias
│
├── pom.xml # Arquivo de configuração do Maven
├── .gitignore
└── README.md


---

## ⚙️ Configuração do Ambiente

### **Pré-requisitos**
- Java 17+ instalado  
- Maven configurado (`mvn -v` para verificar)  
- Navegador (Chrome, Firefox, etc.)  
- IDE (IntelliJ, Eclipse ou VS Code com suporte a Java)

### **Clonar o repositório**
```bash
git clone https ://github.com/seuusuario/e2e-commerce-automation.git
cd e2e-commerce-automation


mvn clean install

mvn test

```