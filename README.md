# Kadu Bellini

Estudo **Sistemas de Informação na UFMS**, trabalho com suporte na **Malti Sistemas** e desenvolvo sistemas e automações para a **Trainner RH**, em Campo Grande, MS.

Boa parte dos meus projetos começa com alguma coisa que vejo no dia a dia: uma rotina repetitiva, dados espalhados ou um sistema que poderia ser mais fácil de usar. Gosto de entender o processo, montar a solução e acompanhar o que acontece depois que ela entra em uso.

Trabalho com desenvolvimento web, integrações e automação. Também cuido da implantação e manutenção das aplicações em Linux.

[**Meu portfólio**](https://kadubxllini.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/kadubxllini/) · [Clasure](https://clasure.com.br)

[Ver imagens e apresentação dos projetos](PROJETOS.md)

<table>
  <tr>
    <td width="50%" align="center"><strong>Estocador</strong><br><a href="PROJETOS.md#estocador"><img src="assets/projects/miniaturas/estocador.png" alt="Estocador" width="100%"></a></td>
    <td width="50%" align="center"><strong>BarberIA</strong><br><a href="PROJETOS.md#barberia"><img src="assets/projects/miniaturas/barberia.png" alt="BarberIA" width="100%"></a></td>
  </tr>
  <tr>
    <td width="50%" align="center"><strong>Crivo</strong><br><a href="PROJETOS.md#crivo"><img src="assets/projects/miniaturas/crivo.png" alt="Crivo" width="100%"></a></td>
    <td width="50%" align="center"><strong>Auto Bellini</strong><br><a href="PROJETOS.md#auto-bellini"><img src="assets/projects/miniaturas/auto-bellini.png" alt="Auto Bellini" width="100%"></a></td>
  </tr>
</table>

## Experiência

**Malti Sistemas** · Analista de suporte · julho de 2026 até hoje

Atendo quem usa o MaltiUp no dia a dia: tiro dúvidas, investigo erros e inconsistências e acompanho cada chamado até a solução. Quando um cliente precisa de um relatório sob medida, eu desenvolvo com SQL e FastReport.

**Trainner RH** · Prestador de serviço · julho de 2026 até hoje

Desenvolvo sistemas e automatizo processos da empresa, da criação à divulgação das vagas. Foi nessa fase que o RADAR, painel que acompanha os processos de recrutamento, ganhou sua versão mais completa.

**Trainner RH** · Estagiário · março de 2024 a junho de 2026

Cuidava do cadastro e da divulgação de vagas, prestava suporte técnico e trabalhava com bancos de dados. Estudando como melhorar o trabalho, automatizei vários processos internos, criei ferramentas para a equipe e desenvolvi a primeira versão do RADAR, em Python e Flask.

## Projetos em que trabalho

### Clasure - sites e sistemas para empresas

Na Clasure, desenvolvemos sites e sistemas para empresas. Trabalho no desenvolvimento das aplicações, nas integrações e na publicação.

<a href="PROJETOS.md#clasure"><img src="assets/projects/miniaturas/clasure.png" alt="Página inicial da Clasure" width="100%"></a>

[Visitar a Clasure](https://clasure.com.br/) · [Ver apresentação](PROJETOS.md#clasure)

### Estocador - gestão para brechós

Estoque, consignação, fornecedores, vendas no PDV e repasses. É um dos projetos em que mais trabalho a ligação entre as regras do negócio e a interface: da entrada de uma peça até a venda e o acerto com o fornecedor.

`TypeScript` · `React` · `Next.js` · `Prisma` · `SQLite`

<a href="PROJETOS.md#estocador"><img src="assets/projects/miniaturas/estocador.png" alt="Painel do Estocador com dados fictícios" width="100%"></a>

[Acessar o Estocador](https://estocador.clasure.com.br) · [Ver mais telas do sistema](PROJETOS.md#estocador) · Código privado

### BarberIA - gestão e agendamento

Sistema para barbearias com agenda, serviços, atendimento e gestão financeira. Trabalho em questões como evitar horários conflitantes, separar os dados de cada estabelecimento e manter compatibilidade com dados antigos.

`Node.js` · `Express` · `EJS` · `SQLite`

<a href="PROJETOS.md#barberia"><img src="assets/projects/miniaturas/barberia.png" alt="Painel do BarberIA com dados fictícios" width="100%"></a>

[Conhecer o BarberIA](https://barberia.clasure.com.br) · [Ver mais telas do sistema](PROJETOS.md#barberia) · Código privado

### Crivo - triagem de candidatos com evidência

Triagem de candidatos criada com a Trainner RH e em uso no dia a dia de um RH. Regras rastreáveis conferem cada requisito de todos os candidatos de uma vaga, e a IA lê só os melhores, com dados pessoais removidos antes do envio e teto de gasto por dia. Cada nota mostra o trecho do currículo que a comprova, o que não atende e o que falta confirmar. A decisão final continua com o recrutador.

`Python` · `FastAPI` · `Next.js` · `TypeScript` · `SQLite` · `Docker`

<a href="PROJETOS.md#crivo"><img src="assets/projects/miniaturas/crivo.png" alt="Ranking de candidatos do Crivo, com dados fictícios" width="100%"></a>

[Conhecer o Crivo](https://crivo.clasure.com.br) · [Ver mais telas do sistema](PROJETOS.md#crivo) · Código privado

### Auto Bellini - vitrine e estoque

Site de veículos com painel administrativo e integração com a API do Shopcar para trabalhar com o estoque da loja.

`React` · `TypeScript` · `PHP` · `SQLite`

<a href="PROJETOS.md#auto-bellini"><img src="assets/projects/miniaturas/auto-bellini.png" alt="Site da Auto Bellini Veículos" width="100%"></a>

[Ver a apresentação](https://www.linkedin.com/feed/update/urn:li:activity:7491292884399472640/)

### HEYO - loja de roupas

Loja de roupas oversized e fitness integrada ao Estocador. O catálogo mantém a ligação entre cada peça, suas opções de cor e tamanho e o estoque de origem; a loja reúne vitrine, contas de clientes e pedidos.

`JavaScript` · `TypeScript` · `Node.js` · `SQLite`

<a href="PROJETOS.md#heyo"><img src="assets/projects/miniaturas/heyo.png" alt="Loja HEYO" width="100%"></a>

[Visitar a HEYO](https://useheyo.com.br) · [Ver a apresentação](PROJETOS.md#heyo) · Código privado

### API Shopcar Clasure - importação de anúncios

Serviço independente para importar dados e URLs de fotos de anúncios do Shopcar. Tem credenciais por empresa e integração por fila, para reutilizar a captura em diferentes sites. Código aberto sob licença MIT.

`Node.js` · `Playwright` · `Chromium` · `SQLite`

<a href="PROJETOS.md#api-shopcar-clasure"><img src="assets/projects/miniaturas/api-shopcar.png" alt="API Shopcar Clasure lendo um anúncio fictício" width="100%"></a>

[Ver o código e a documentação](https://github.com/kadubxllini/api-shopcar-clasure) · [Ver apresentação](PROJETOS.md#api-shopcar-clasure)

## Outros trabalhos

Além dos sites, trabalho com **SQL, Firebird e relatórios em FastReport**, incluindo consultas, manutenção e migração de bases. O suporte me aproxima dos problemas que aparecem quando alguém realmente depende do sistema para trabalhar.

Também uso IA no desenvolvimento e monto fluxos com agentes para pesquisa, conteúdo e tarefas operacionais. Isso envolve integrar ferramentas, guardar o contexto necessário e conferir o resultado. Tenho trabalhado bastante com aprovações, recuperação de falhas e prevenção de ações duplicadas nesses fluxos.

Na infraestrutura, uso **Linux, SSH, Docker e systemd** para publicar aplicações, acompanhar logs e manter serviços e backups.

## Projetos com código público

<table>
  <tr>
    <td width="45%"><a href="https://github.com/kadubxllini/api-shopcar-clasure"><img src="assets/projects/miniaturas/api-shopcar.png" alt="Tela do projeto API Shopcar Clasure" width="100%"></a></td>
    <td width="55%"><strong><a href="https://github.com/kadubxllini/api-shopcar-clasure">API Shopcar Clasure</a></strong><br>Importação de anúncios do Shopcar com Node.js, Playwright, fila e credenciais por empresa. Código aberto sob licença MIT.</td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/gDABLIUolf/progweb-lojaonline"><img src="assets/projects/miniaturas/vestebem.png" alt="Tela do projeto VesteBem" width="100%"></a></td>
    <td width="55%"><strong><a href="https://github.com/gDABLIUolf/progweb-lojaonline">VesteBem</a></strong><br>E-commerce acadêmico feito em equipe, com Java, Spring Boot, Vue.js e PostgreSQL.</td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/kadubxllini/projeto_jarvis"><img src="assets/projects/miniaturas/jarvis.png" alt="Tela do projeto Jarvis Acadêmico" width="100%"></a></td>
    <td width="55%"><strong><a href="https://github.com/kadubxllini/projeto_jarvis">Jarvis Acadêmico</a></strong><br>Assistente em Python para consultar PDFs com RAG e busca semântica, além de organizar tarefas e estudos.</td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/kadubxllini/radar-trainner"><img src="assets/projects/miniaturas/radar.png" alt="Tela do projeto RADAR Trainner" width="100%"></a></td>
    <td width="55%"><strong><a href="https://github.com/kadubxllini/radar-trainner">RADAR Trainner</a></strong><br>Painel em Python e Flask para acompanhar vagas, processos de recrutamento e movimentações diárias.</td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/kadubxllini/presenca"><img src="assets/projects/miniaturas/presenca.png" alt="Tela do projeto Controle de Faltas" width="100%"></a></td>
    <td width="55%"><strong><a href="https://github.com/kadubxllini/presenca">Controle de Faltas</a></strong><br>Aplicação com Node.js, Express e SQLite para acompanhar faltas nas disciplinas da faculdade.</td>
  </tr>
</table>

Os projetos misturam trabalho, estudo e ideias próprias. Alguns têm código privado; os públicos mostram outras partes do que venho aprendendo e construindo.

Se quiser conversar sobre algum deles ou sobre uma oportunidade, pode me chamar pelo [LinkedIn](https://www.linkedin.com/in/kadubxllini/).
