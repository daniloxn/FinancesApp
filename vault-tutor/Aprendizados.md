# O que já aprendemos

## Decisões de projeto
- **2026-12-12**: stack escolhida: Spring Boot + Maven + PostgreSQL em Docker.
- **2026-12-12**: foco no backend Java com testes automatizados desde o início. O front (design Stitch) fica para depois.
- **2026-12-12**: o aluno escreve os testes; o tutor não entrega a suíte pronta.
- **2026-12-13**: ordem de trabalho: regras de negócio antes do login. Primeira funcionalidade: cadastrar um lançamento.
- **2026-12-13**: Java 25 escolhido como versão do projeto, por compatibilidade com Spring Boot. Instalado e configurado no PC pelo aluno.

## Conceitos apresentados
- **Barra de abas inferior** (*bottom tab bar*): navegação fixa na parte de baixo do app. Apresentado.
- **JDK** (*Java Development Kit*): kit com o compilador e o ambiente de execução Java. Apresentado.
- **Maven**: ferramenta que compila, roda testes e baixa dependências do `pom.xml`. Apresentado.
- **Docker / container**: programas isolados, usados aqui para o PostgreSQL. Apresentado.

## Ambiente e versões
- `java -version`: Java ativo no sistema (`PATH`). Apresentado.
- `mvn -version`: versão do Maven e do Java que o Maven usa (`JAVA_HOME`). Apresentado em 2026-12-13.
- Versão de Java esperada pelo projeto: propriedade `java.version` em `<properties>` no `pom.xml`. Apresentado em 2026-12-13.
- `./mvnw` (Maven Wrapper): fixa a versão do Maven, não a do Java. Apresentado em 2026-12-13.

## Processo
- Ensinar o fluxo de dev junto com o projeto, uma etapa por vez.
- Roteiro de 0 a 6: etapa 0 (ambiente) concluída em 2026-12-13 (Docker funcionando, Java 25 escolhido, Maven 3.10.0).
- Etapa 1 (projeto Spring Boot rodando) concluída em 2026-12-13.
- Etapa 2 (git e repositório remoto) concluída em 2026-12-13: repositório na raiz do projeto, push feito. Próxima: etapa 3, branch e pull request.

Glossário completo: `tutor-programacao/glossario.md` na pasta da skill.
