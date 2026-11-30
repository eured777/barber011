# Site RED DO CORTE (HTML, CSS e JS)

Este é o site publicado no Vercel (a pasta `docs/` é a raiz do deploy).

## Estrutura

- `index.html`: a única página. As telas são trocadas pelo endereço (`#/agendar`, `#/painel`...).
- `css/`: estilos.
  - `styles.css`: cores, fontes e componentes base.
  - `calendar.css`: calendário e colunas de horário.
  - `gallery.css`: galeria de cortes e ampliação de foto.
  - `responsive.css`: adaptação para tablet e computador.
- `js/`: lógica.
  - `config.js`: dados da barbearia (serviços, horários, contato, contas de teste).
  - `app.js`: telas, agendamento, painel do barbeiro e demais funções.
- `img/`: fotos opcionais (o `config.js` diz quais arquivos usar).

## Dados fora do código

Agendamentos, avisos, ajustes do admin, galeria e tema ficam no navegador de cada pessoa (localStorage). Não há banco de dados ainda.
