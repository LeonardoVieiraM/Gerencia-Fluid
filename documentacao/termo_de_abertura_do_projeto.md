# FLUID - Termo de Abertura de Projeto (TAP) no.: 01

**Data:** 07/09/2025

---

## 1. IDENTIFICAÇÃO DO PROJETO

| Item | Descrição |
|------|-----------|
| **1.1 Nome do Projeto:** | Fluid |
| **1.2 Gerente do Projeto:** | Leonardo Vieira Machado |
| **1.3 Clientes do Projeto:** | Cristiano de Macêdo Neto, Cleiton Silva Tavares, Michelle Nery Nascimento |
| **1.4 Tipo de Projeto:** | [X] Desenvolvimento de novo produto |
| **1.5 Objetivo do projeto:** | Inovação nos meios de comunicação através de tradução de mensagens em tempo real entre usuários. |
| **1.6 Benefícios que justificam o projeto:** | Comunicação sem barreiras linguísticas, fortalecimento das relações interpessoais e uma rede social de uso simplificado. |
| **1.7 Qualidade esperada do produto final (requisitos de qualidade):** | Um aplicativo de mensagens entre duas partes com tradução automática e instantânea, onde o sistema deve suportar ao menos 10 idiomas diferentes, latência fim-a-fim deve ser ≤ 800 milissegundos por mensagem (receber → traduzir → entregar) e a latência fim-a-fim (P99) deve ser ≤ 1,5 segundos. O sistema também irá possuir disponibilidade mensal de 99%. A aplicação também deve ser compatível com as seguintes plataformas: • versão 138 do Google • Versão 15 do Android • Versão 18 do IOS |

---

## 2. ESCOPO PRELIMINAR E PREMISSAS

### 2.1 O que será feito (escopo do projeto)

O escopo do projeto abrange o desenvolvimento de uma aplicação de mensagens com tradução simultânea para web e mobile, utilizando React e Flutter respectivamente, com back-end em Node.js integrado ao Kafka para mensageria e PostgreSQL para persistência, priorizando funcionalidades essenciais de gerenciamento de perfil, contatos, conversas e tradução automática em até 10 idiomas, atendendo a requisitos não-funcionais de desempenho (latência ≤800ms), compatibilidade com versões específicas de plataformas e suporte a 2.000 usuários simultâneos com 99% de disponibilidade mensal.

### 2.2 O que não será feito no projeto (contra-escopo)

A aplicação não contará com versão offline, não realizará cobranças, pagamentos ou gestão de assinaturas dentro do chat. Também não oferecerá chamadas de voz ou vídeo, não gerará mensagens automaticamente sem ação do usuário, não terá integração com imagens ou documentos e não disponibilizará funcionalidades de grupos ou canais.

### 2.3 Resultados / serviços / produtos a serem entregues

1. Rede social multiplataforma funcional
2. Tradutor automático embutido nas comunicações entre usuários.
3. Gerenciamento de contatos integrado

### 2.4 Condições para início do projeto

- Requisitos validados pelo P.O.
- Contratos validados.
- Início devidamente documentado

---

## 3. ESTIMATIVA DE PRAZO

| Item | Valor |
|------|-------|
| **3.1 Prazo previsto (horas):** | 400 |
| **3.2 Data prevista de início:** | 01/08/2025 |
| **3.3 Data prevista de término:** | 01/12/2025 |

---

## 4. ESTIMATIVA DE CUSTO

| Item de custo | Qtd. horas | Valor / hora | Valor total |
|---------------|------------|--------------|-------------|
| **4.1 Recursos Humanos:** Desenvolvedores Front/Back-end, Engenheiros de Software, Scrum master e PO’s. | 640 | R$ 100,00 | R$ 64.000,00 |
| **4.2 Hardware:** aluguel de Notebooks/Desktops para desenvolvedores e de Servidores para Testagem / Deploy inicial. | 500 | R$ 100,00 | R$ 50.000,00 |
| **4.3 Rede e serviços de hospedagem:** | 350 | R$ 100,00 | R$ 35.000,00 |
| **4.4 Software de terceiros:** | 600 | R$ 100,00 | R$ 60.000,00 |
| **4.5 Serviços e treinamento:** | 250 | R$ 100,00 | R$ 25.000,00 |
| **4.6 Total Geral:** | | | **R$ 234.000,00** |

---

## 5. PARTES INTERESSADAS

| Nome | Papel no projeto | Assinatura |
|------|------------------|------------|
| André Xavier Lazarini | Responsável pelas atividades administrativas | AX |
| João Pedro Guimarães Ribeiro | Responsável por coletar dados e analisar informações | JP |
| Henrique Póvoa Peixoto | Atua no desenvolvimento, planejamento e parte técnica | HP |
| Lucas Flor Vilela | Responsável por monitorar os processos e entregas do projeto | LF |
| Leonardo Vieira Machado | Apoia o time nas tarefas administrativas | LV |
| Tiago Assunção de Sousa | Executa tarefas técnicas de acordo com o escopo do projeto | TA |

---

## Observações:

- As estimativas de prazo e custo são aproximadas e podem variar ao longo do projeto, devendo ser revistas após o detalhamento dos requisitos.
- Este documento, após ser completamente preenchido, deve ser assinado pelos responsáveis do projeto (gestores envolvidos).
- Este documento, se aprovado na **reunião de kickoff**, autoriza o início do projeto de acordo com a especificação supra e as normas da empresa.
