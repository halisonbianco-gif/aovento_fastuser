# aovento — API Fast v1

## Preparação
WordPress: UNREEL EVENTOS → Configurações → CDNs e streams.
Cadastre até cinco streams com host RTMP, chave e HTML do player. Marque os disponíveis.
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
Editar o evento não reagenda reservas confirmadas. Reagendamento/cancelamento por API não estão nesta versão.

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
