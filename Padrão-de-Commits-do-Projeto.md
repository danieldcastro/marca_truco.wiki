# 📜 Padrão de Commits do Projeto 🎭  

Para manter nosso histórico de commits organizado, bonito e compreensível até para o nosso "eu do futuro", seguimos a convenção **Conventional Commits**.  

### 🌟 Como escrever um commit?  
Cada commit deve seguir este formato:  
```bash
<sufixo>: <descrição breve no infinitivo>
```
Exemplo:  
```bash
feat: adicionar modo noturno para proteger os olhos dos jogadores
```

### 📌 Sufixos que utilizamos  

| Sufixo  | Quando usar? | Exemplo |
|---------|------------|---------|
| **feat**  | Quando adicionamos uma nova funcionalidade ao projeto.  | `feat: permitir que o jogador grite "truco!" pressionando um botão`  |
| **fix**   | Quando corrigimos um bug (malditos bugs! 🐛).  | `fix: corrigir pontuação errada quando o jogador blefa e perde feio`  |
| **chore** | Para tarefas que não mudam a funcionalidade do código, mas são necessárias.  | `chore: atualizar dependências para evitar bugs misteriosos`  |
| **refactor** | Quando melhoramos o código sem mudar a lógica.  | `refactor: remover código duplicado que só servia para confundir`  |
| **docs**  | Para mudanças na documentação.  | `docs: adicionar exemplo de como configurar o Firebase`  |
| **revert** | Quando precisamos desfazer algo que deu ruim.  | `revert: desfazer commit que trocava os times sem motivo aparente`  |
| **build**  | Para alterações que afetam o sistema de build ou dependências.  | `build: atualizar versão do Flutter porque sim`  |
| **ci**  | Para mudanças na configuração do CI/CD.  | `ci: corrigir pipeline que insistia em falhar às 3h da manhã`  |
| **test**  | Quando adicionamos ou ajustamos testes.  | `test: criar teste para garantir que ninguém pode marcar 15 pontos de uma vez`  |

---

### 💡 Dicas bônus  
✅ **Use commits curtos e diretos.**  
❌ **Não escreva**: `fix: ajeitei umas paradas que estavam estranhas`  
✅ **Escreva**: `fix: corrigir cálculo de pontuação na rodada final`  

✅ **Seja específico e objetivo.**  
✅ **Se precisar de mais detalhes, use a descrição do commit.**  

Com esse padrão, nosso histórico de commits será tão organizado quanto uma boa mão de truco! 🃏🔥  

---

📝 **Atenção, devs!** Todos os commits devem ser feitos em **inglês**. Sim, até aquele "ajustezinho rápido"! 😆 Isso não só deixa o projeto mais profissional, como também evita que o "future you" se pergunte: *"O que diabos eu quis dizer com ‘arrumei umas paradas’?"* 🤔✨  

Let’s keep it professional, folks! 🚀🌍