# Restful Booker API Tests

Projeto de portfólio para praticar testes de API com Postman e execução automatizada com Newman no GitHub Actions.

## Collection

Importe `restful-booker-postman-v2.json` no Postman (**Import → Files**). Execute os requests na ordem da collection; o token e o ID da reserva são salvos automaticamente para os requests seguintes.

## Testes implementados

- **Ping (`GET /ping`)**: valida resposta HTTP `201`.
- **Create token (`POST /auth`)**: valida HTTP `200` e a presença do token.
- **Create booking (`POST /booking`)**: valida HTTP `200`, confirma que `bookingid` é numérico e salva o ID.
- **Get booking (`GET /booking/{id}`)**: valida HTTP `200`, nome, sobrenome e datas de check-in/check-out.
- **Update booking (`PUT /booking/{id}`)**: o Pre-request gera nome, sobrenome, preço, depósito, datas e necessidades diferentes a cada execução. Os testes validam status, JSON e os valores retornados.
- **Delete booking (`DELETE /booking/{id}`)**: valida HTTP `201`.
- **Verify deleted booking (`GET /booking/{id}`)**: confirma que a reserva excluída retorna HTTP `404`.

O `PUT` e o `DELETE` usam o token gerado por **Create token**. O `GET` e as operações de alteração usam o ID criado por **Create booking**.

## Executar localmente

Com Node.js instalado, execute na pasta do projeto:

```bash
npx newman run restful-booker-postman-v2.json
```

## GitHub Actions

O workflow `.github/workflows/postman-ci.yml` roda a collection com Newman em cada `push` e `pull request` para `main` ou `master`.

Para iniciar manualmente uma nova execução:

1. Abra a aba **Actions** do repositório.
2. Selecione **Postman Collection Tests**.
3. Clique em **Run workflow**, escolha a branch `main` e confirme em **Run workflow**.

Para repetir uma execução anterior, abra o run e escolha **Re-run all jobs**. O resultado de cada execução fica registrado no próprio run do Actions.

A pipeline testa a API pública Restful Booker; não há etapa de deploy porque o serviço é de demonstração e não pertence a este projeto. A API e os dados são compartilhados, então a disponibilidade pode variar.

## Recursos

- [Documentação Restful Booker](https://restful-booker.herokuapp.com/apidoc/index.html)
- [Newman](https://www.npmjs.com/package/newman)
