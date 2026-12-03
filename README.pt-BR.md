# FC Trade Manager — Testes de API

[English](README.md) | **Português (BR)**

![Postman](https://img.shields.io/badge/Postman-collection-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-6.x-FF6C37)
![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)

Suíte de **testes automatizados de API** do [FC Trade Manager](https://github.com/fc-trade-manager/backend): uma collection do Postman executada pela linha de comando com o **Newman**, que gera relatórios JUnit e HTML. Cobre autenticação, catálogo, preços, watchlist, trades, dashboard, alertas, isolamento de dados entre usuários e health checks, e segue a parte de API do [plano de testes](https://github.com/fc-trade-manager/docs).

> **Projeto de fã não oficial.** Não é afiliado, endossado nem conectado à Electronic Arts. Todos os dados usados nos testes são fictícios.

---

## Sumário

- [O que é coberto](#o-que-é-coberto)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Pré-requisitos](#pré-requisitos)
- [Rodando a suíte](#rodando-a-suíte)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Relatórios](#relatórios)
- [Como a suíte funciona](#como-a-suíte-funciona)
- [Limitações conhecidas](#limitações-conhecidas)
- [Repositórios relacionados](#repositórios-relacionados)

---

## O que é coberto

74 requests em 8 pastas. O nome de cada request começa com o ID do plano de testes (`API-AUT-01`, `API-WL-05-A`...), então uma falha no relatório aponta direto para o plano.

| Pasta | IDs | O que verifica |
| --- | --- | --- |
| Authentication (AUT) | `API-AUT` | Cadastro, e-mail duplicado, dados inválidos, login, rotação do refresh token e detecção de reuso, logout, rotas protegidas sem token |
| Catalog (CAT) | `API-CAT` | Listagem pública, filtros (overall, posição, raridade, nome), paginação, paginação inválida, carta por id |
| Prices (PRC) | `API-PRC` | Preço manual, validação de faixa (200 a 15.000.000), histórico de 24h / 7d / 30d, período inválido, carta inexistente, preço manual sobre o simulado (RN10) |
| Watchlist (WL) | `API-WL` | Adicionar, validação das metas, duplicidade, atualizar, último preço e variação de 24h, ordenação, remover |
| Trades and Dashboard (TRD) | `API-TRD` | Compra e venda, validação, lucro após a taxa de 5% e custo médio, vender mais que a posição, consistência ao editar e excluir, totais do dashboard |
| Alerta (ALT) | `API-ALT` | Alertas de compra e venda, sem duplicidade, rearme, mudança de meta, marcar como lido |
| Isolation (ISO) | `API-ISO` | Um usuário não lê, altera nem apaga item de watchlist, trade ou alerta de outro |
| Health (HLT) | `API-HLT` | `/health` e `/health/ready` |

## Estrutura do repositório

```
api-testing/
├── collections/    Collection do Postman
├── environments/   Environments do Postman (teste local)
├── reports/        Saída do Newman (ignorada pelo git)
└── package.json    Newman e o reporter HTML, mais os scripts de execução
```

## Pré-requisitos

- **Node.js 20 ou superior**.
- A **API rodando em modo de teste**. Não é opcional: os testes de alerta esperam o serviço em segundo plano, então ele precisa checar rápido e nenhum preço simulado pode mudar uma carta no meio de um teste.

| Configuração | Valor de teste | Padrão |
| --- | --- | --- |
| `PriceAlert:CheckIntervalSeconds` | `5` | `60` |
| `PriceSimulation:Enabled` | `false` | `true` |

Com o ambiente Docker Compose, use o override de teste (`docker-compose.test.yml`), que já define as duas.

Sem Docker, defina como variáveis de ambiente **no mesmo terminal** que inicia a API (valem só para aquela sessão):

```powershell
# PowerShell, na pasta da solution do backend
$env:PriceAlert__CheckIntervalSeconds = "5"
$env:PriceSimulation__Enabled = "false"
dotnet run --project FcTradeManager.API --launch-profile http
```

A API precisa responder na `baseUrl` do environment (`http://localhost:5041` por padrão).

## Rodando a suíte

```bash
npm install            # só na primeira vez
npm test               # suíte completa, banco sem histórico de preços
npm run test:seeded    # suíte completa, banco com o price_seed.sql carregado
npm run test:folder -- "Alerts (ALT)"   # uma pasta só
```

Use o nome da pasta exatamente como aparece na collection. Para apontar para outra API sem editar o environment:

```bash
npm test -- --env-var baseUrl=http://localhost:8080
```

No CI use `npm ci` em vez de `npm install`.

### Usando o Postman

Importe a collection e o environment, escolha o environment no canto superior direito e rode a collection com o Collection Runner. Valem os mesmos requisitos sobre a API.

## Variáveis de ambiente

Definidas no arquivo em `environments/`:

| Variável | Padrão | Significado |
| --- | --- | --- |
| `baseUrl` | `http://localhost:5041` | URL base da API |
| `alertIntervalSeconds` | `5` | Deve ser igual ao `PriceAlert:CheckIntervalSeconds` da API. A suíte usa o valor para decidir quanto esperar pelos alertas |
| `seeded` | `false` | `true` quando os preços de demonstração (`price_seed.sql`) estão carregados no banco |

O resto (tokens, ids de cartas, nomes de usuário) é criado e guardado pela própria suíte durante a execução.

### Por que existe o `seeded`

A variação de 24h depende de um snapshot com pelo menos 24 horas, e a API só grava preços com a hora atual. Esse histórico antigo só pode vir do seed, e o caso oposto (cartas sem nenhum histórico) só existe sem ele. Os dois cenários não cabem no mesmo banco:

| | `seeded=false` | `seeded=true` |
| --- | --- | --- |
| `API-WL-05-A` (variação a partir de snapshot de 24h ou mais) | pulado | roda |
| `API-WL-05-B` (dois preços recentes e um preço só) | roda | pulado |

No CI, rode a suíte duas vezes: uma com o banco limpo e outra depois de carregar o seed. Em execuções locais com um banco que já tem preços, mantenha `seeded=true` no seu próprio arquivo de environment (`*.local.postman_environment.json` é ignorado pelo git).

## Relatórios

Os dois são gravados em `reports/`, que é criada automaticamente:

- `reports/report.html`: relatório visual com cada request, asserção e falha.
- `reports/junit.xml`: para sistemas de CI publicarem como resultado dos testes.

![report](docs/img/report.png)

## Como a suíte funciona

- **Autocontida.** Cada pasta começa cadastrando um usuário novo e as cartas são sorteadas, então as execuções nunca dependem de dados anteriores e nada precisa ser limpo. O banco cresce a cada execução; zere com `docker compose down -v` quando quiser um estado limpo.
- **Pré-condições no pre-request script.** Os casos que precisam de estado (trades, alertas, dados de outro usuário) o montam pela API antes do request testado, e o request em si é o último passo do cenário.
- **Polling, não esperas fixas.** Os testes de alerta consultam `GET /api/alerts` por um tempo limitado. Se o alerta não aparecer, o setup falha com uma mensagem que cita as configurações acima.
- **Um helper de asserções.** Todo request confere o status, tempo de resposta abaixo de 1000 ms e, nos erros, uma `message` (ou os `errors` de validação).

## Limitações conhecidas

- **A checagem de 1000 ms reprova o teste.** O plano de testes a trata como aviso, conceito que o Newman não tem.
- **Não dá para criar preço simulado pela API.** O `API-PRC-06` verifica a regra RN10 como invariante (nenhum preço simulado divide o minuto com um manual); o caso exato do "mesmo minuto" é coberto pelos testes unitários do backend.
- **Pipelines** (GitHub Actions e Azure DevOps) estão planejados e ainda não fazem parte deste repositório.

## Repositórios relacionados

| Repositório | Descrição |
| --- | --- |
| [backend](https://github.com/fc-trade-manager/backend) | API ASP.NET Core testada |
| [frontend](https://github.com/fc-trade-manager/frontend) | Interface React |
| [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Gera o `price_seed.sql` |
| [docs](https://github.com/fc-trade-manager/docs) | Requisitos e plano de testes |
| [e2e-testing](https://github.com/fc-trade-manager/e2e-testing) | Suíte E2E (Playwright) |
| [performance-testing](https://github.com/fc-trade-manager/performance-testing) | Suíte de performance (k6) |
