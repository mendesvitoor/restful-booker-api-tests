# Restful Booker API Tests

Projeto de portfólio para praticar testes de API com Postman e execução automatizada com Newman no GitHub Actions.

## Collection

Importe `restful-booker-postman-v2.json` no Postman (**Import → Files**). A coleção cobre:

- Health check (`GET /ping`)
- Autenticação (`POST /auth`)
- Criação e consulta de reserva (`POST /booking`, `GET /booking/{id}`)
- Atualização completa com dados gerados dinamicamente (`PUT /booking/{id}`)
- Exclusão e confirmação de resposta `404` (`DELETE`, depois `GET`)

Os requests precisam ser executados em ordem. A coleção salva automaticamente o token e o ID criado para uso nos requests seguintes.

## Executar localmente

Com Node.js instalado, execute na pasta do projeto:

```bash
npx newman run restful-booker-postman-v2.json
```

## CI no GitHub Actions

O workflow `.github/workflows/postman-ci.yml` executa a collection com Newman automaticamente em cada `push` e `pull request` direcionado às branches `main` ou `master`. O resultado dos testes aparece na aba **Actions** do repositório.

A pipeline faz testes de integração contra a API pública Restful Booker; não há etapa de deploy porque este projeto testa um serviço público de demonstração. A disponibilidade e os dados desse serviço são compartilhados e podem variar.

## Recursos

- [Documentação Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html)
- [Newman](https://www.npmjs.com/package/newman)
