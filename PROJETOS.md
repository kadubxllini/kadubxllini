# Projetos

Alguns dos projetos em que trabalho têm código privado. Esta página reúne imagens, contexto e links para conhecer o que foi construído.

## Clasure

Na Clasure, desenvolvemos sites e sistemas para empresas. O site institucional apresenta os serviços e mostra como a equipe trabalha.

![Página inicial da Clasure](assets/projects/clasure.png)

[Visitar a Clasure](https://clasure.com.br/)

## Estocador

Gestão de estoque, consignação, vendas e repasses para brechós e lojas. O trabalho envolve ligar a entrada da peça à venda e ao acerto com o fornecedor, mantendo os dados de cada estabelecimento separados.

TypeScript, React, Next.js, Prisma e SQLite.

![Dashboard do Estocador com dados fictícios](assets/projects/estocador.png)

Componentes reais do painel e da navegação renderizados em ambiente local isolado, com respostas de API fictícias. Nenhuma conta, venda ou banco de produção foi usado.

[Visitar o Estocador](https://estocador.clasure.com.br)

## BarberIA

Sistema de gestão e agendamento para barbearias. Reúne agenda, serviços, profissionais, clientes, comandas e financeiro. Entre os cuidados de implementação estão os conflitos de horário, as permissões da equipe e a separação entre estabelecimentos.

Node.js, Express, EJS e SQLite.

![Dashboard do BarberIA com dados fictícios](assets/projects/barberia.png)

Aplicação real executada localmente com agenda, clientes e financeiro fictícios em banco de teste isolado.

[Visitar o BarberIA](https://barberia.clasure.com.br)

## HEYO

Loja de roupas oversized e fitness integrada ao Estocador. O sistema de estoque fornece produtos, fotos e disponibilidade; a loja organiza a apresentação das peças, as contas de clientes e os pedidos.

JavaScript, TypeScript, Node.js e SQLite.

![Loja HEYO](assets/projects/heyo.png)

[Visitar a HEYO](https://useheyo.com.br)

## Auto Bellini

Site institucional e vitrine de veículos, com painel administrativo e integração com o Shopcar. A manutenção inclui a apresentação do estoque, atualização das informações e publicação na hospedagem PHP.

React, TypeScript, Vite, PHP e SQLite.

![Site da Auto Bellini Veículos](assets/projects/auto-bellini.png)

[Visitar a Auto Bellini](https://autobelliniveiculos.com.br)

## Casa ReKe Fantasias

Vitrine e loja online ligada ao catálogo do Estocador. O projeto reúne busca, seleção de peças, contas de clientes, pedidos e integração de pagamentos. Preço e disponibilidade são conferidos no servidor.

TypeScript, React, Next.js, Vinext, Drizzle e SQLite.

![Catálogo público da Casa ReKe Fantasias](assets/projects/casa-reke.png)

[Visitar a Casa ReKe](https://fantasias.clasure.com.br)

## Crivo

Triagem de candidatos com evidência, criada pela Clasure em parceria com a Trainner RH (antes chamada IA Seleção) e em uso no dia a dia de um RH. Regras rastreáveis conferem cada requisito de todos os candidatos de uma vaga, e a IA lê somente os melhores, com dados pessoais removidos antes do envio e teto de gasto por dia. Cada nota mostra o trecho do currículo que a comprova, o que não atende e o que falta confirmar. A decisão final continua com o recrutador.

Python, FastAPI, TypeScript, Next.js, SQLite e Docker.

![Início do Crivo, com as vagas abertas e quantos candidatos já foram avaliados](assets/projects/crivo-inicio.png)

![Ranking de candidatos de uma vaga no Crivo](assets/projects/crivo-ranking.png)

![Evidências de um candidato no Crivo: cada requisito com o trecho do currículo que o comprova](assets/projects/crivo-evidencias.png)

Telas reais do sistema, executado localmente com uma empresa, vagas e candidatos fictícios criados só para esta demonstração. A triagem foi rodada de verdade, com as regras locais. Nenhum currículo, candidato ou conta real aparece.

[Conhecer o Crivo](https://crivo.clasure.com.br) · Código privado

## API Shopcar Clasure

API independente para capturar dados de veículos e URLs de fotos de anúncios do Shopcar. A integração usa uma fila de pedidos e credenciais próprias por empresa, permitindo reutilizar o serviço em diferentes sites. O preenchimento pode ser revisado no painel antes de salvar o anúncio.

Node.js, Playwright, Chromium e SQLite. Código aberto sob licença MIT.

![Saída do parser da API Shopcar em um anúncio fictício](assets/projects/api-shopcar.png)

Saída real do parser da API, executado sobre um anúncio de exemplo criado para esta demonstração.

[Ver o repositório, a documentação e os exemplos](https://github.com/kadubxllini/api-shopcar-clasure)

## Sobre as imagens

Capturas feitas em novembro de 2026. As vitrines foram capturadas em páginas públicas. Os dashboards foram renderizados localmente com dados sintéticos, conforme descrito em cada projeto. As demonstrações não representam resultados comerciais nem dados de clientes. Os links de cada projeto indicam quando há código público disponível.

[Voltar ao perfil](README.md)
