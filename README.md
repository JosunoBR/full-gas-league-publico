# Full Gas League

Plataforma completa para gestão de campeonatos de automobilismo virtual, desenvolvida para organizar temporadas, pilotos, equipes, corridas, resultados, pontuações, punições e estatísticas em um único ecossistema web e Android.

A Full Gas League substitui controles manuais e planilhas por um sistema centralizado, com cálculo automatizado de pontos, classificações atualizadas, calendário de provas, perfis de pilotos e equipes, notícias, regulamentos e comunicados oficiais.

**Site:** [www.fullgasleague.com.br](https://www.fullgasleague.com.br)

## O que a plataforma faz

### Gestão do campeonato

- Cadastro e organização de temporadas e grids
- Gestão de pilotos, equipes e construtores
- Calendário de corridas e sessões
- Registro de resultados por prova
- Classificação de pilotos atualizada automaticamente
- Classificação de construtores/equipes
- Histórico de desempenho por piloto e equipe
- Estatísticas, pódios e registros da carreira dos pilotos
- Perfis individuais de pilotos e equipes
- Fotos de perfil por grid

### Sistema de pontuação

- Distribuição automática de pontos conforme a posição final
- Pontuação adaptada ao tamanho do grid, incluindo grids de 20 e 22 pilotos
- Consideração de pole position e volta mais rápida
- Atualização imediata das classificações após o lançamento dos resultados
- Cálculo de pontos de pilotos e construtores
- Histórico e rastreabilidade das pontuações

### Punições, protestos e conduta

- Registro de punições e advertências
- Desconto automático de pontos quando aplicável
- Acompanhamento de protestos
- Sistema de conduta dos pilotos, com pontuação própria
- Deduções relacionadas a protestos, advertências e ausências
- Consulta ao histórico disciplinar

### Equipes e reservas

- Campeonato de equipes com pilotos titulares
- Cadastro de pilotos reservas oficiais
- Lista ampliada de reservas para substituições
- Classificação secundária por equipes
- Organização dos pilotos por grid e temporada

### Grid invertido e equilíbrio competitivo

- Suporte a grid invertido em campeonatos de pilotos
- Distribuição automática de carros conforme a classificação dos construtores
- Regras voltadas ao equilíbrio entre os participantes

### Conteúdo e comunicação

- Publicação de notícias e destaques
- Carrossel de notícias na plataforma
- Área de regulamentos oficiais
- Comunicados e avisos de punições
- Divulgação de calendário, resultados e classificações
- Integração com os canais oficiais da liga

## Aplicativo Android

O aplicativo Android consome a API da plataforma e permite acompanhar o campeonato pelo celular:

- Classificação de pilotos em tempo real
- Classificação de construtores
- Calendário de corridas
- Resultados detalhados das provas
- Posições finais, voltas mais rápidas e punições
- Perfis e estatísticas dos pilotos
- Filtros por grid, temporada e equipe
- Cache local para consulta de informações já carregadas
- Notificações sobre novidades, corridas e mudanças de classificação

## Painel administrativo

A área administrativa concentra a operação da liga:

- Gestão de temporadas e grids
- Administração de pilotos e equipes
- Lançamento e manutenção de resultados
- Controle de punições e protestos
- Gestão do calendário de eventos
- Publicação de notícias, regulamentos e comunicados
- Acompanhamento das classificações e estatísticas

## API

A plataforma possui API REST para integração entre o sistema web, o aplicativo Android e outros clientes autorizados. A API disponibiliza, entre outros recursos:

- Notícias
- Classificação de pilotos por grid
- Classificação de construtores por grid
- Calendário de corridas
- Resultados detalhados por prova
- Lista e perfis de pilotos
- Lista e perfis de equipes

As áreas administrativas utilizam autenticação por token, enquanto os recursos públicos de consulta atendem o site e o aplicativo.

## Arquitetura e tecnologias

### Backend

- Python
- Flask
- API REST
- Autenticação JWT
- Banco de dados relacional
- Modelagem de pilotos, equipes, temporadas, pistas, corridas e resultados
- Hospedagem em produção no PythonAnywhere
- Domínio personalizado

### Frontend web

- HTML5
- CSS3
- JavaScript
- Templates Jinja2
- Interface responsiva
- Portais público e administrativo separados

### Android

- Aplicativo nativo Android
- Integração com a API REST
- Cache local
- Notificações push
- Navegação otimizada para acompanhamento do campeonato

## Benefícios para a liga

- Elimina cálculos manuais de classificação
- Reduz erros na soma de pontos e punições
- Centraliza pilotos, equipes, corridas e resultados
- Mantém histórico e estatísticas organizados por temporada
- Facilita a divulgação de resultados e comunicados
- Permite aos pilotos acompanhar o campeonato pelo site e pelo Android
- Dá à administração controle completo sobre grids, regras e eventos

## Canais oficiais

- **Site:** [www.fullgasleague.com.br](https://www.fullgasleague.com.br)
- **Instagram:** [@fullgasleagueofficial](https://www.instagram.com/fullgasleagueofficial/)
- **YouTube:** [@FullGasLeagueF1Oficial](https://www.youtube.com/@FullGasLeagueF1Oficial)
- **E-mail:** fullgasracingf1@gmail.com

## Sobre este repositório

Este repositório é a apresentação pública da Full Gas League. O código-fonte, as configurações de produção, os dados internos e os arquivos do sistema são mantidos em repositório privado.

## Desenvolvimento

Projeto desenvolvido por **Josué Nogueira**, por meio da **Nogueira Sistemas**, especializada em sistemas web e aplicativos Android sob medida.

**Instagram:** [@nogueira.sistemas](https://www.instagram.com/nogueira.sistemas/)
