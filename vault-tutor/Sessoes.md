# Registro de sessões

Uma entrada por chamada da skill. Entradas mais novas ficam no fim.

Formato:
## AAAA-MM-DD: assunto
- Visto: o que foi explicado ou praticado.
- Entendido: o que o aluno confirmou com as próprias palavras.
- Pendente: o que ficou para a próxima sessão.

---

## 2026-12-12: configuração do tutor e do vault
- Visto: stack definida (Spring Boot, Maven, PostgreSQL em Docker) e roteiro de backend com testes desde a etapa 0.
- Entendido: nada novo registrado ainda.
- Pendente: iniciar a etapa 0 (ambiente: JDK, Maven, Docker).

## 2026-12-13: verificação do ambiente (etapa 0)
- Visto: checagem de Docker, Java e Maven.
- Entendido: nada novo confirmado com as próprias palavras ainda.
- Resultado: Docker funcionando; Java 27; Maven 3.10.0. Etapa 0 cumprida.
- Pendente: criar o projeto Spring Boot (etapa 1).
- Decisão: Java 25 escolhido e instalado pelo aluno (o Java 27 não foi adotado). Confirmação de `java -version` e `mvn -version` ainda pendente.
- Feedback do aluno: as instruções pediam execução de comandos sem explicar função, uso e motivo. Regra permanente registrada em `estilo.md` e `historico.md`.
- Entendido (parcial): o aluno associou `mvn -version` à checagem de versão, mas achou que ele mostra a versão esperada pelo projeto. Corrigido: o Maven mostra o Java que usa, e a versão esperada fica em `java.version` no `pom.xml`.
- Pendente: aluno comparar `java.version` no `pom.xml` com a saída de `mvn -version`; gerar o projeto e rodar `./mvnw spring-boot:run` (etapa 1).
- Atualização: aluno informou `java.version` = 25 no `pom.xml`. Falta a linha "Java version" do `mvn -version` para fechar a comparação.
- Resolvido: `pom.xml` com `java.version` = 25 e `mvn -version` usando Java 25. Comparação fechada; a checagem de versão foi entendida na prática.
- Pendente: rodar `./mvnw spring-boot:run` na pasta do projeto e confirmar a linha `Started` no log (etapa 1).
- Resolvido: etapa 1 concluída. Projeto gerado em `financesapp-backend/` e a aplicação subiu (linha `Started` apareceu). Spring Boot e Maven subiram para Iniciante.
- Pendente: etapa 2 (git). Sobra um `financesapp-backend.zip` na raiz do projeto, a confirmar com o aluno.
- Resolvido: etapa 2 concluída. Repositório remoto criado no GitHub (`daniloxn/FinancesApp`), push feito, zip removido. Verificado: `target/` está no `.gitignore`; `vault-tutor/` e `stitch_financeiro_premium_dark_mode/` foram versionados e enviados.
- Atenção: branch local é `master` e a remota é `main`. Git sobe para Iniciante.
- Pendente: etapa 3 (branch e pull request). Aluno deve escolher a primeira funcionalidade do backend.
- Decisão: primeira funcionalidade = cadastrar um lançamento (ordem B: regras antes do login). Etapa 3 em andamento: primeiro alinhar a branch e definir as regras do lançamento.
- Revisão do git (aluno pediu ajuda após possível erro): branch `master` renomeada para `main` (ok); commit local não enviado `04b0189 teste de branch` com `reademe.md` (nome com erro); remote se chama `main` em vez de `origin`; arquivo `gitignore` sem ponto solto na raiz; alterações de `vault-tutor/` ainda sem commit. Aguardando decisão do aluno sobre desfazer o commit de teste e corrigir os nomes.
- Revisão 2 do git: remote renomeado para `origin` (ok); `gitignore` renomeado para `.gitignore` (ok); `reademe.md` ainda com nome errado, commitado em `27b8f62 teste`. Problema: `origin/main` (commit `32911c7 Initial commit`, criado no GitHub) não tem histórico em comum com o `main` local; `main` local está rastreando `origin/master`. Aguardando decisão sobre unir os históricos e qual branch padrão usar.
- Pergunta do aluno: começar pelo login? Aluno adicionou as telas `login` e `login desktop` na pasta do design. Tutor recomendou deixar a autenticação para depois das regras de negócio. Aguardando decisão e a escolha da primeira funcionalidade.
