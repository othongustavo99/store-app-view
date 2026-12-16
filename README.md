<div align="center">

# HzStore | Frequência40 Store App

**E-commerce mobile · Plataforma white-label · Gestão comercial integrada**

Uma base de software reutilizável para transformar a operação de lojistas em uma experiência de compra digital, com aplicativo de vendas, administração e infraestrutura de integração comercial.

![Status](https://img.shields.io/badge/Status-Demonstração%20%2F%20evolução-2563EB?style=flat-square)
![Flutter](https://img.shields.io/badge/Flutter-Mobile-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-API-202020?style=flat-square&logo=fastify&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-Infraestrutura-131415?style=flat-square&logo=railway&logoColor=white)

[Visão geral](#visão-geral) · [Interface](#interface) · [Funcionalidades](#funcionalidades) · [Arquitetura](#arquitetura) · [Engenharia](#desafios-de-engenharia) · [Qualidade](#qualidade-e-estágio-do-produto)

Desenvolvido por **[@othongustavo99](https://github.com/othongustavo99)** · **[Frequência40](https://frequencia40.com.br)**

<br/>

<img src="assets/screenshots/01-vitrine.jpeg" width="29%" alt="Vitrine mobile HzStore com categorias e produtos" />
<img src="assets/screenshots/03-produto-variantes.jpeg" width="29%" alt="Detalhe de produto com seleção de cor e tamanho" />
<img src="assets/screenshots/05-carrinho.jpeg" width="29%" alt="Carrinho de compras com itens, quantidades e subtotal" />

<sub>Capturas reais do aplicativo em execução, utilizando uma loja de demonstração.</sub>

</div>

---

## Visão geral

O **Frequência40 Store App**, apresentado visualmente como **HzStore**, é um projeto autoral de desenvolvimento full stack voltado à digitalização do comércio local. A proposta combina uma vitrine mobile, ferramentas de gestão para o lojista e uma API própria, com uma arquitetura preparada para reutilização da mesma base de código em diferentes estabelecimentos.

O modelo white-label permite configurar a identidade de cada loja, seu catálogo, regras comerciais e parâmetros de distribuição do aplicativo. A solução parte de um caso de uso de varejo de moda, com produtos que possuem variações de cor e tamanho, estoque, carrinho e pedidos.

| Dimensão | Escopo técnico |
| :--- | :--- |
| Produto | Aplicativo de e-commerce com experiência de compra e administração |
| Modelo | White-label, com dados e permissões associados à loja |
| Front-end | Flutter, Dart, Riverpod e GoRouter |
| Back-end | API REST em Fastify, TypeScript e PostgreSQL |
| Integrações | Infraestrutura ERP/PDV e preparação de pagamentos e frete |
| Estágio | Demonstração funcional e evolução comercial; homologação externa pendente |

### Problema e proposta

Pequenos lojistas precisam apresentar produtos, controlar variantes e estoque, organizar pedidos e acompanhar o atendimento sem depender de uma solução construída do zero para cada estabelecimento. O projeto busca oferecer uma base comum configurável, mantendo a identidade de cada negócio e separando as responsabilidades da interface, das regras comerciais e dos conectores externos.

## Interface

As seis capturas fornecidas documentam a experiência mobile da loja demonstrativa e da administração. Elas não representam vendas ou clientes comerciais efetivamente ativos.

<table>
  <tr>
    <th width="33%">01 · Vitrine</th>
    <th width="33%">02 · Categorias</th>
    <th width="33%">03 · Produto e variantes</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/01-vitrine.jpeg" width="100%" alt="Página inicial com busca, categorias e seleção de produtos" /></td>
    <td align="center"><img src="assets/screenshots/02-categorias.jpeg" width="100%" alt="Lista de categorias de produtos" /></td>
    <td align="center"><img src="assets/screenshots/03-produto-variantes.jpeg" width="100%" alt="Produto com preço, seleção de cor, tamanho e disponibilidade" /></td>
  </tr>
  <tr>
    <td>Descoberta de produtos, busca e navegação principal.</td>
    <td>Organização do catálogo por categorias.</td>
    <td>Seleção de SKU por cor e tamanho antes da compra.</td>
  </tr>
  <tr>
    <th>04 · Detalhes e avaliações</th>
    <th>05 · Carrinho</th>
    <th>06 · Administração</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/screenshots/04-detalhes-avaliacoes.jpeg" width="100%" alt="Detalhes, guia de tamanhos, atendimento e avaliações do produto" /></td>
    <td align="center"><img src="assets/screenshots/05-carrinho.jpeg" width="100%" alt="Carrinho com controle de quantidades e resumo de compra" /></td>
    <td align="center"><img src="assets/screenshots/06-administracao.jpeg" width="100%" alt="Menu administrativo de pedidos, inventário, produtos, cupons, atendimento, frete e equipe" /></td>
  </tr>
  <tr>
    <td>Informações de entrega, atendimento e avaliações.</td>
    <td>Itens, quantidades e resumo antes do checkout.</td>
    <td>Central de operações do lojista.</td>
  </tr>
</table>

## Funcionalidades

### Experiência de compra

| Módulo | Funcionalidades implementadas na base |
| :--- | :--- |
| Vitrine e catálogo | Busca, categorias, marcas, filtros e ordenação de produtos. |
| Produtos | Variantes de cor e tamanho, imagens por variante, disponibilidade e avaliações. |
| Jornada de compra | Favoritos, carrinho persistido por identificadores, cupons e checkout. |
| Entrega e retirada | Retirada com orientações e entrega local com faixas de CEP e taxa configurável. |
| Conta e pedidos | Endereços, histórico de compras, acompanhamento e atendimento. |

### Administração comercial

| Módulo | Funcionalidades implementadas na base |
| :--- | :--- |
| Catálogo e inventário | Cadastro de produtos, categorias, variantes e movimentações de estoque. |
| Pedidos e expedição | Acompanhamento, filtros, preparação de pedidos e gestão de retirada. |
| Promoções | Cupons e regras comerciais. |
| Atendimento e pós-venda | Comunicação com clientes, fluxos de acompanhamento e estrutura de reembolso controlado. |
| Equipe | Vínculos por loja e papéis OWNER, MANAGER e STAFF. |
| Identidade | Nome, slogan, cores, imagens, prévia visual e checklist de preparação. |
| Integrações | Configuração, monitoramento e diagnóstico de conectores, com ativação controlada. |

## Arquitetura

```mermaid
flowchart TD
    C[Flutter - experiência de compra] --> API[Fastify REST API - TypeScript]
    A[Flutter - administração] --> API
    API --> AUTH[Autenticação e autorização por loja]
    API --> DOMAIN[Catálogo, estoque, checkout e pedidos]
    AUTH --> DB[(PostgreSQL)]
    DOMAIN --> DB
    DOMAIN --> EVENTS[Fila de eventos externos]
    EVENTS --> WORKERS[Workers e conectores isolados]
    WORKERS -. Homologação por lojista .-> ERP[Omie / Bling / Olist-Tiny]
    WORKERS -. Intercâmbio assistido .-> CSV[Importação e exportação CSV]
    DOMAIN -. Operação piloto .-> PAY[Mercado Pago / Melhor Envio]
    CONFIG[Configuração white-label e provisionamento] --> API
    CONFIG --> C
    CONFIG --> A
```

A arquitetura principal utiliza o aplicativo Flutter conectado à API REST hospedável no Railway, com PostgreSQL para persistência relacional. As regras de negócio são aplicadas pelo servidor; as integrações externas são organizadas em conectores independentes. O caminho Firebase legado é preservado para compatibilidade, enquanto as novas funcionalidades comerciais se concentram na API própria.

### Stack tecnológica

| Tecnologia | Aplicação |
| :--- | :--- |
| Flutter / Dart | Interface mobile e administrativa, componentes e navegação. |
| Riverpod / GoRouter | Gerenciamento de estado e roteamento. |
| Node.js / Fastify / TypeScript | Serviços REST, validação e regras de negócio. |
| PostgreSQL / pg | Modelo relacional, transações, integridade e migrações SQL. |
| Zod / jose | Validação de contratos e autenticação JWT. |
| Firebase | Caminho legado e infraestrutura complementar, conforme configuração. |
| Docker / Railway | Empacotamento e infraestrutura de implantação do backend. |
| GitHub Actions | Verificações automatizadas de qualidade. |
| OpenAPI | Contrato documentado para integrações externas. |

## Desafios de engenharia

**White-label e separação por estabelecimento.** Configuração de marca e provisionamento por loja, com verificação de UUID, slug e ambiente no aplicativo. O processo de build utiliza parâmetros específicos por cliente sem incorporar credenciais comerciais. A autorização associa operações ao estabelecimento e aos papéis da equipe.

**Consistência das operações comerciais.** Modelagem de produtos, variantes, inventário, pedidos, pagamentos e cupons; validação de valores no servidor e uso de transações, revisões e restrições SQL onde aplicável.

**Segurança de APIs.** Autenticação JWT, rotação de refresh tokens, armazenamento de hashes, validação de entrada, controle de acesso por loja, rate limiting e auditoria. Segredos permanecem no servidor; a seleção do backend é explícita em builds release.

**Integrações resilientes.** Fila com reserva temporária de eventos (lease), confirmações ACK/NACK, prevenção de reenvios inseguros, persistência de estado, conciliação e revisão humana de operações incertas. Os conectores são desenvolvidos com ativação explícita e limites por loja.

**Migração e evolução incremental.** Preservação do caminho Firebase legado durante a evolução para API própria; migrações versionadas do PostgreSQL e verificações de build para reduzir riscos de configuração incorreta.

## Integrações comerciais

| Integração | Escopo e situação |
| :--- | :--- |
| Omie, Bling e Olist/Tiny | Conectores com rotinas de catálogo, exportação assistida de pedidos, fila, diagnóstico e conciliação; testes offline, homologação real por cliente ainda necessária. |
| CSV | Intercâmbio assistido, validação de arquivos, pedidos e conciliação com revisão humana. |
| Mercado Pago | Caminho de pagamentos e estornos limitado ao piloto autorizado; operação real depende de configuração e homologação. |
| Melhor Envio | Caminho de cotação/frete limitado ao piloto autorizado; operação real depende de configuração e homologação. |
| Configuração multi-loja | Planejamento individual de pagamentos, estornos e frete, sem ativação automática ou cofre de credenciais por loja nesta fase. |

O projeto não é um ERP fiscal próprio, nem declara compatibilidade comercial certificada com os fornecedores. A preparação para múltiplas lojas não equivale a pagamentos, frete ou estornos multiempresa já homologados.

## Qualidade e estágio do produto

O repositório contém **25 migrações SQL versionadas**, testes de backend, testes de widgets Flutter e rotinas automatizadas de pré-validação white-label. O workflow de integração contínua contempla backend, conectores, preparação de builds e Flutter, sem publicar aplicativos ou habilitar provedores comerciais.

Na documentação da **Fase 5.22**, estão registrados os seguintes resultados de validação offline:

| Verificação documentada | Resultado |
| :--- | :--- |
| Testes do backend | 235 de 235 aprovados |
| Testes Node.js dos conectores | 396 de 396 aprovados |
| Compilação TypeScript | Concluída |
| Widgets Flutter desta fase | Escritos; execução não registrada nessa rodada |
| Migration 025 | Inspecionada; execução em PostgreSQL real não registrada nessa rodada |

Esses resultados são históricos, referentes à fase indicada, e não uma nova execução da suíte ou certificação de produção. A homologação com fornecedores, a validação em aparelhos reais, a distribuição e a operação comercial por lojista ainda exigem verificações específicas.

### Próximas etapas

- Homologação integrada da demonstração e validação da jornada completa de compra em dispositivos reais.
- Cofre de credenciais por estabelecimento e roteamento seguro de pagamentos, frete e webhooks.
- Homologação de conectores ERP/PDV e operação piloto monitorada por cliente.

## Desenvolvimento

Projeto autoral desenvolvido por **[@othongustavo99](https://github.com/othongustavo99)**, por meio da **Frequência40**. O trabalho abrange desenvolvimento mobile, construção de APIs, modelagem de banco de dados, regras de negócio, integração de sistemas, automação de builds e testes de software.

Este repositório de apresentação documenta a experiência visual e os principais aspectos técnicos do projeto. O código-fonte comercial e as configurações operacionais permanecem no repositório privado. As imagens exibem a loja demonstrativa e não constituem comprovação de clientes ativos, faturamento ou volume de vendas.

---

<div align="center">

**HzStore · Frequência40**

*Programando o futuro.*

[GitHub do desenvolvedor](https://github.com/othongustavo99) · [frequencia40.com.br](https://frequencia40.com.br)

</div>
