# Testes de API com Playwright – Restful Booker

Testes automatizados da API pública **Restful Booker** (https://restful-booker.herokuapp.com) com **Playwright** e **JavaScript**. O fluxo acompanha um agendamento do começo ao fim: login, criação, consulta, alteração e exclusão.

## O que é testado

| Teste | Método | Status esperado |
|---|---|---|
| Login com sucesso | `POST /auth` | 200 |
| Realizar agendamento com sucesso | `POST /booking` | 200 |
| Consultar agendamento com sucesso | `GET /booking/{id}` | 200 |
| Alterar agendamento com sucesso | `PUT /booking/{id}` | 200 |
| Alteração parcial com sucesso | `PATCH /booking/{id}` | 200 |
| Excluir agendamento com sucesso | `DELETE /booking/{id}` | 201 |

Além do status, os testes conferem os dados da resposta, como nome, valor e datas. Na exclusão, só o status é conferido.

São 6 testes, repetidos nos 3 projetos da configuração do Playwright (Chromium, Firefox e WebKit), o que dá 18 execuções.

Resultado da execução na API real em 30/12/2026: 18 de 18 passaram.

## Pontos de atenção

- Os testes rodam em sequência, porque um depende do outro: o login gera o token e a criação gera o número do agendamento usado nos testes seguintes.
- A API é pública e pode ficar lenta ou fora do ar.
- São testes de API, então nenhum navegador é aberto e não é preciso instalar os navegadores do Playwright.

## Como executar

Com Git e Node.js instalados:

```bash
git clone https://github.com/MarcioGuerra1/Booking148.git
cd Booking148
npm install
npm test
```

Para abrir o relatório em HTML:

```bash
npx playwright show-report
```

## Autor

Marcio Guerra – QA | Analista de Teste