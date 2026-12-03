# Student Register (cadastro de alunos)
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Desenvolvendo uma API REST em JAVA e utilizando o framework Spring. A finalidade dessa aplicação é de: leitura escrita, atualização e deleção de informações referente a o cadastro de alunos

## O que pratiquei aqui
- CRUD de alunos com DTOs de request/update/response e status de matrícula (`StatusRegistrationEnum`)
- Exceções próprias (`ObjectNotFoundException`, `UnprocessableEntityException`) tratadas em `ExceptionHandlerStudentRegister`
- Segurança básica (`SecurityConfig`) e `docker-compose.yml` em `local/`

## Stack
- Java 11 · Spring Boot 2.7.14 · JPA · Bean Validation · Spring Security · PostgreSQL · Lombok · Maven

## Como rodar
Suba o PostgreSQL com `local/docker-compose.yml` (a aplicação aponta para `localhost:5441`, banco `student_register`) e rode:
```bash
./mvnw spring-boot:run
```

## Por onde começar a ler
- [`app/src/main/java/br/com/api/studentregister/controller/StudentRegisterController.java`](app/src/main/java/br/com/api/studentregister/controller/StudentRegisterController.java) — endpoints
- [`app/src/main/java/br/com/api/studentregister/exception/ExceptionHandlerStudentRegister.java`](app/src/main/java/br/com/api/studentregister/exception/ExceptionHandlerStudentRegister.java) — erros
- [`app/src/main/java/br/com/api/studentregister/config/SecurityConfig.java`](app/src/main/java/br/com/api/studentregister/config/SecurityConfig.java) — segurança

## O que eu faria diferente hoje
- Cobrir com testes JUnit 5 + Mockito (e Testcontainers para o banco), em vez de testar só chamando a API na mão.
- Trocar a segurança básica por JWT e usar `record` nos DTOs.
