# Site Na Régua (HTML, CSS e JS)

Este é o site publicado no Vercel. A pasta `docs/` é a raiz do deploy (configurada no projeto do Vercel).

## Estrutura

```
docs/
  index.html            página única: as telas trocam pelo endereço (#/agendar, #/painel...)
  vercel.json           cabeçalhos de segurança e URLs limpas
  css/
    styles.css          cores, fontes e componentes base
    calendar.css        calendário e colunas de horário
    gallery.css         galeria de cortes e ampliação de foto
    responsive.css      adaptação para tablet e computador
    account.css         painel da conta (ícone de usuário)
  js/
    config.js           dados da barbearia: serviços, horários, contato e contas de teste
    app.js              telas, agendamento, painel do barbeiro e demais funções
  img/                  logo da marca e fotos opcionais (o config.js diz quais usar)
```

## Telas (dentro de index.html)

| Endereço | Tela |
|---|---|
| `#/` | Início (com galeria de cortes) |
| `#/agendar` | Agendar horário (precisa de login) |
| `#/meus-agendamentos` | Agendamentos do cliente (precisa de login) |
| `#/servicos` | Serviços e preços |
| `#/notificacoes` | Avisos da barbearia (precisa de login) |
| `#/painel` | Painel do barbeiro (só admin) |
| `#/configuracoes` | Configurações, tema, letra e perfil |
| `#/sobre` | Sobre a barbearia |
| `#/fale-conosco` | Contato (admin edita) |
| `#/entrar` | Login |

## Dados fora do código

Agendamentos, avisos, ajustes do admin, galeria, tema e perfil ficam no navegador de cada pessoa (localStorage). Não há banco de dados ainda (Supabase não criado).
