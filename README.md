# aovento — API Fast v1

Atualizado em 03/12/2026. Esta documentação distingue o contrato implementado das evoluções propostas. Exemplos usam dados fictícios.

## Endpoints implementados

| Método | Caminho | Finalidade |
| --- | --- | --- |
| POST | `/wp-json/aovento/v1/fast/events` | Criar cliente, se necessário, evento, ingresso, sala e reserva |
| GET | `/wp-json/aovento/v1/fast/events` | Consultar cliente e histórico pelo parâmetro `organizer_email` |

Não existem ainda endpoints independentes de validação da chave, inicialização de cliente, edição de evento ou upload de arquivos. A chave é validada em cada chamada existente.

## Preparação
WordPress: UNREEL EVENTOS → Configurações.
- **CDNs**: configure até cinco streams, com host RTMP, chave e player HLS (`.m3u8`) ou código embed.
- **Parceiros e API**: liste parceiros, gere e revogue chaves.
- **Reservas CDN**: consulte, edite, cancele ou restaure reservas.
Marque como disponíveis somente as streams configuradas e testadas.
Gere uma chave por parceiro. Ela aparece uma única vez: guarde-a no servidor, nunca no navegador.
O player roda em iframe isolado; players que exigem cookies ou acesso ao documento pai precisam ser adaptados.

## Autenticação
HTTPS obrigatório. Cabeçalho Authorization: Bearer ID_DO_PARCEIRO.SEGREDO.
O parceiro envia o e-mail do organizador, sem senha. Somente usuários vinculados ao parceiro ficam acessíveis.

## Criação
POST https://aovento.app.br/wp-json/aovento/v1/fast/events
Content-Type: application/json

```json
{
 "request_id": "pedido-parceiro-000001",
 "name": "Evento do parceiro",
 "description": "Descrição do evento.",
 "date": "2030-10-10",
 "time": "20:00",
 "timezone": "America/Sao_Paulo",
 "ticket_price_cents": 4990,
 "organizer_email": "cliente@example.com",
 "organizer_display_name": "Mariana Silva"
}
```

BRL, valor em centavos. Reserva de 3 horas a partir de um início futuro.
request_id: 8–80 letras, números, hífen ou sublinhado, único por parceiro.
Repetir os mesmos dados devolve o evento existente; outros dados com o mesmo ID geram conflito.
Conta nova: devolve user.id, username, email, created e password. A senha aparece somente na criação inicial.
Fast não tem acesso aos painéis nem login visual. E-mails existentes fora do parceiro são recusados sem alterar senha.
Retorna created_event_id, ticket_id e events com todo o histórico desse usuário, inclusive eventos passados.
Cada evento inclui sala, URLs de evento e Direct Show, início/fim UTC, estado, ingressos vendidos, vouchers e tempo restante.
stream.rtmp_host e stream.rtmp_key só aparecem para reservas futuras/em andamento com permissão ativa.
Taxa da plataforma: 25%. Custos de gateway são separados conforme apuração existente.

## Histórico
GET https://aovento.app.br/wp-json/aovento/v1/fast/events?organizer_email=cliente%40example.com
Mesmo cabeçalho Authorization. Sem chaves RTMP em reservas encerradas.
remaining_seconds: zero antes do início ou depois do término. seconds_until_start: espera até o início.
spectators: null; spectators_status: cdn_metrics_not_connected. Não há métricas reais da CDN conectadas.

## Respostas
201 criado; 200 histórico/repetição; 400 dados inválidos; 401/403 autenticação/HTTPS; 404 usuário fora do parceiro; 409 conflito, stream indisponível ou estrutura indisponível; 503 frontend indisponível.

## Organizador
Admin libera aovideo no cadastro do organizador. Em Salas, escolha a fonte “aovideo CDN” e abra “aovideo CDN — ver, reservar ou trocar stream”.
Definir data/hora do evento, escolher a sala e reservar. Ela usará o player reservado. Host e chave são restritos ao responsável e admin.
A reserva e a troca são feitas em um popup, sem sair da página. Antes do início, é possível trocar por outra stream disponível no mesmo intervalo. A fonte “aovideo (custom)” usa os campos manuais e não reserva uma stream do pool.
A alteração do horário do evento sincroniza suas reservas ativas para três horas a partir do início, com verificação de conflitos. Na administração de reservas, o horário é ajustado pelo cadastro do evento. Cancelar libera a stream, mas preserva histórico, idempotência e consumo da cota. Restaurar exige horário futuro e disponibilidade. Reagendamento/cancelamento por API não estão nesta versão.

## Limites
Reservas impedem sobreposição dentro da plataforma. Desligamento RTMP, rotação automática de chave e espectadores reais dependem da API da CDN.
Cadastre e teste credenciais/players reais antes de habilitar streams. O pacote não inclui essas credenciais.

## Nome de exibição
organizer_display_name é opcional, texto de 1 a 250 caracteres. Ao criar, salva o nome no WordPress. Para cliente já vinculado ao parceiro, atualiza o nome quando informado. Sem o campo, preserva o nome existente; novas contas mantêm o padrão anterior. O retorno user.display_name inclui o nome salvo. Mudar esse campo exige novo request_id; uma repetição não altera dados.

## Limite por usuário Fast
Cada cliente pode criar 5 eventos no total. Eventos passados, arquivados ou cancelados continuam contando. O limite é por usuário, não por chave do parceiro; uma chave pode atender vários usuários.
As respostas de criação, repetição e consulta incluem:

```json
"quota": {
  "event_limit": 5,
  "events_created": 2,
  "events_remaining": 3
}
```

O sexto evento retorna HTTP 409 com código fast_event_limit e data.quota. Nenhuma conta, evento ou reserva é criada nessa tentativa. Reenviar um request_id já concluído não consome outra vaga. Solicitações que falham não consomem vagas. A aquisição de eventos extras ainda não está disponível.


## Fluxo atual do parceiro

1. O servidor do parceiro guarda a chave e a envia como `Authorization: Bearer ID_DO_PARCEIRO.SEGREDO` por HTTPS.
2. Para consultar um cliente já vinculado, faz GET de eventos com `organizer_email`.
3. Para o primeiro evento, faz POST com os dados completos. A plataforma cria o cliente se necessário e reserva uma stream disponível automaticamente.
4. O parceiro guarda a senha inicial, se precisar dela, a partir da primeira resposta. Não há recuperação dessa senha pela API. A conta Fast não permite login visual ou acesso ao painel.
5. Consultas posteriores retornam usuário, cota e histórico, nunca senha. Clientes de outro parceiro ou cadastrados fora da integração não são apropriados automaticamente.

Uma chave atende vários clientes e eventos; o limite inicial é por cliente. Não enviar a API key ao navegador ou aplicativo distribuído. A API autentica o parceiro, não substitui o login dos usuários do portal do parceiro.

## Exemplo de consulta

```sh
curl --get 'https://aovento.app.br/wp-json/aovento/v1/fast/events' \
  --header "Authorization: Bearer $FAST_API_TOKEN" \
  --data-urlencode 'organizer_email=cliente@example.com'
```

## Contrato das respostas

- `user`: `id`, `username`, `email`, `display_name`. Na criação de evento inclui `created`; `password` apenas quando a conta acaba de ser criada.
- `quota`: `event_limit`, `events_created`, `events_remaining`.
- `events`: histórico dos eventos do cliente vinculados ao parceiro, incluindo passados e reservas canceladas.
- POST inicial: HTTP 201, `replayed: false`, `created_event_id`, `ticket_id`.
- POST repetido: HTTP 200, `replayed: true`, `created_event_id`; não retorna `ticket_id`, `created` ou senha novamente.
- GET: HTTP 200, `user`, `quota`, `events`.

Cada item de `events` contém:

| Campo | Significado |
| --- | --- |
| `event_id`, `room_id`, `name` | Identificação do evento e sala |
| `event_status` | Status cadastrado no evento |
| `reservation_status` | `scheduled`, `active`, `ended` ou `cancelled` |
| `event_url`, `directshow_url` | Links públicos do evento e fluxo Direct Show |
| `starts_at`, `ends_at` | Datas ISO 8601 em UTC, com sufixo Z |
| `timezone` | Fuso usado no cadastro |
| `platform_fee_percent` | 25 nesta versão |
| `tickets_sold` | Soma de ingressos pagos com valor positivo e sem reembolso registrado |
| `voucher_redemptions` | Soma dos ingressos pagos por voucher, sem reembolso registrado |
| `spectators` | `null` até integrar métricas da CDN |
| `spectators_status` | `cdn_metrics_not_connected` |
| `remaining_seconds` | Tempo restante durante a reserva ativa; zero fora dela |
| `seconds_until_start` | Espera até reserva futura; zero fora desse estado |
| `stream` | Quando disponível: `id`, `rtmp_host`, `rtmp_key` |

`stream` é omitido após o fim ou cancelamento, quando a stream está desabilitada ou quando o organizador não possui permissão aovideo. O embed e a URL HLS são usados pelo player da plataforma; não integram esse objeto de resposta.

## Validação e erros

`name` é obrigatório, até 200 caracteres; `description` é texto obrigatório (pode ser vazio), até 20.000 bytes. `ticket_price_cents` deve ser inteiro de 0 a 100.000.000, em BRL. Data `AAAA-MM-DD`, hora `HH:MM`, fuso IANA válido e início futuro. O término é calculado em três horas; não enviar término customizado esperando que seja aplicado.

Erros seguem o formato WordPress REST: `code`, `message`, `data.status`; o erro de limite também inclui `data.quota`.

| HTTP / código | Ação do parceiro |
| --- | --- |
| 400 `invalid_json`, `invalid_field`, `invalid_fields`, `invalid_display_name` | Corrigir dados antes de reenviar |
| 401 `unauthorized` | Conferir chave ativa e cabeçalho Bearer |
| 403 `https_required` | Usar HTTPS |
| 404 `not_found` | Cliente não encontrado nesta integração; não interpretar como autorização para acessar outra conta |
| 409 `fast_event_limit` | Cliente consumiu os cinco eventos |
| 409 `fast_request_failed` | Conferir mensagem: conflito de request_id, falta de stream, horário inválido, organizador suspenso ou falha transacional |
| 503 `unavailable` | Frontend necessário não está disponível; contatar administrador |

Repetir a mesma criação após timeout deve usar o mesmo `request_id` e os mesmos dados. Isso evita duplicação. Se a resposta inicial foi perdida, a repetição não devolve a senha: não gerar outro evento só para tentar recuperá-la. Alterações no payload de uma solicitação concluída exigem outro identificador e representam uma nova criação, não uma edição.

Não interpretar o redirecionamento do checkout como prova de pagamento: a liberação depende da confirmação no sistema de pagamentos. A API Fast cria o ingresso, mas não cobra o comprador nem processa cartão diretamente.

## Evolução proposta — ainda não implementada

### Separar autenticação do parceiro e inicialização do cliente

Planejamos separar o fluxo em:

1. **Validar parceiro**: confirmar chave ativa e capacidades da integração.
2. **Iniciar cliente**: receber e-mail e nome; criar conta sem exigir evento ou consultar cliente já vinculado. Nova conta retorna senha uma única vez, cota inicial e lista de lives. Conta existente retorna dados, cota e lives sem senha.
3. **Criar e consultar eventos**: continuar o fluxo atual.

Os caminhos e contratos dessas novas operações ainda não foram definidos. Não chamar endpoints inventados a partir desses nomes. Gerenciar/editar eventos e subir arquivos também não estão disponíveis na API atual.

### Mensalidade Fast

Está prevista uma assinatura mensal que dará ao cliente mais eventos e acessos além dos cinco iniciais. **Não há assinatura, compra de cota extra ou renovação automática implementada nesta versão.**

Antes de implementar, definir: quantidade de eventos por plano, o significado e a quantidade de “acessos”, validade e acúmulo de saldo, regra de renovação, tratamento de inadimplência/cancelamento/reembolso e efeito sobre eventos já agendados.

O futuro saldo deverá ser creditado somente após confirmação de pagamento, sem duplicar benefícios em webhooks repetidos. A consulta deverá distinguir a cota inicial dos benefícios da assinatura e informar o saldo disponível. Os nomes dos novos campos serão documentados após definição e implementação; os campos atuais de `quota` continuam refletindo o limite fixo de cinco eventos.
