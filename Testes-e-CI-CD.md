### **🧪 Testes Automatizados**  
O projeto usará **integration_test** para testes de UI e funcionalidades principais.  

📌 **Rodando testes de integração:**  
```sh
flutter test integration_test
```

### **⚙️ CI/CD com Codemagic**  
O **Codemagic** será usado para **builds automáticos** e **deploys OTA** com **Shorebird**.  

📌 **Pipeline do Codemagic:**  
1️⃣ Executar testes com `dart test`.  
2️⃣ Criar build de produção.  
3️⃣ Publicar versão no Shorebird para atualizações OTA.  
