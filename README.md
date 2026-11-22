# Victor Barreto Andrade Gonçalves

Estudante de Engenharia de Computação na Universidade SENAI CIMATEC (Salvador, BA). Gosto de construir IA que
funciona dentro de sistemas de verdade: com dados medidos, regras claras sobre o que a IA pode fazer sozinha
e testes que mostram se ela está ajudando.

*Computer Engineering student in Brazil. I build AI that works inside real systems: measured data, clear limits
on what the AI may do on its own, and tests that show whether it helps.*

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-portifolio--one--zeta--47.vercel.app-1F3A5F)](https://portifolio-one-zeta-47.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Victor%20Gon%C3%A7alves-0A66C2)](https://www.linkedin.com/in/victor-barreto-andrade-gon%C3%A7alves-8148872ba/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-VictorGoncalves-FFD21E)](https://huggingface.co/VictorGoncalves)
[![E-mail](https://img.shields.io/badge/E--mail-victorba.goncalves%40gmail.com-555555)](mailto:victorba.goncalves@gmail.com)

## Projeto principal: [EduBot](https://github.com/VictorBarretoAndrade/EduBot)

**Uma plataforma de estudo que percebe quando o aluno está ficando para trás e age antes que ele desista.**

O EduBot acompanha como cada estudante realmente estuda (quanto leu de cada seção, quanto assistiu dos vídeos,
como foi em cada tentativa de quiz) e estima, competência por competência, o quanto ele domina o conteúdo. Com
isso, um agente de IA monta materiais de reforço personalizados, conversa com o aluno em estilo socrático (com
perguntas, sem entregar a resposta) e avisa o professor quando alguém entra em risco de evasão. O professor
continua no controle: as ações de maior impacto do agente esperam a aprovação dele.

**Reconhecimento:** 2º lugar na Grand Final do **HACKaSTONE 2026** (Amsterdã), competição mundial de IA agentiva
para educação, e base do meu artigo como autor principal, apresentado na **Conference AI for Education The
Netherlands 2026**.

**Meu papel:** líder do projeto e líder técnico de uma equipe de 8 pessoas. Defini a arquitetura, integrei
back-end, front-end e a camada de IA, corrigi uma falha de SQL injection e levei a correção dos quizzes para o
servidor, para que a nota não dependa do navegador do aluno.

**Como funciona:**

- **Dados honestos de engajamento:** leitura por seção (descontando aba escondida e tempo parado), progresso real
  em vídeo e podcast, e tentativas de quiz corrigidas no servidor.
- **Modelo do aluno:** domínio de 0 a 1 por competência com *Bayesian Knowledge Tracing*, incluindo esquecimento
  com o tempo e revisão espaçada.
- **Agente híbrido:** 6 regras pedagógicas determinísticas decidem *se* e *quando* intervir, a custo zero. Quando
  é hora de agir, um loop de uso de ferramentas com 11 ferramentas escolhe *como*, com níveis de autonomia (só
  leitura, automático, automático com limite, fila de aprovação), validação de todo ID no servidor, *circuit
  breaker*, teto de gasto diário e registro de auditoria de cada decisão.
- **Provedor de IA trocável:** Azure AI Foundry, AWS Bedrock (Claude), API da Anthropic ou um modo simulado
  determinístico para testes.

**Em números:**

| | |
|---|---|
| Testes automatizados | **332** (pytest), todos passando |
| API | 67 endpoints Flask, MySQL com 31 tabelas, React + TypeScript, Docker Compose |
| Latência do agente (100 execuções por capacidade) | de 3,6 s (mensagem motivacional) a 12,0 s (material personalizado com uso de ferramentas) |
| Custo estimado de IA | cerca de **US$ 0,08 por aluno por mês** num uso regular |

## Destaques

- **2º lugar mundial** na BRICS Hi-Tech Future Skills Competition 2026, em IA industrial (final presencial em
  Ecaterimburgo, Rússia).
- **2º lugar na Grand Final do HACKaSTONE 2026** com o EduBot.
- **Autor principal** de artigo apresentado em conferência internacional (Amsterdã).
- 6º lugar na Final Nacional do AWS DeepRacer e programação competitiva em C++ (Maratona SBC/ICPC).

## Outros projetos

| Projeto | O que é | Resultado medido |
|---|---|---|
| [**CobotSort AI**](https://github.com/VictorBarretoAndrade/BRICS_CobotSort) · [detector](https://huggingface.co/VictorGoncalves/cobotsort-yolo11n-cubes) | Célula robótica simulada: um braço robótico separa peças por cor usando um detector treinado só com imagens sintéticas, com camada de segurança e um agente que recebe ordens em português | mAP@50 de **0,991** com iluminação nunca vista; 0 contatos não planejados em 20 ciclos |
| [**PedidoJSON PT-BR**](https://github.com/VictorBarretoAndrade/PedidoJSON-PTBR) · [modelo](https://huggingface.co/VictorGoncalves/pedidojson-ptbr-qwen2.5-1.5b-lora) | Modelo de linguagem pequeno (1,5B) ajustado para transformar pedidos de delivery escritos de qualquer jeito em dados estruturados, sem inventar produtos | Acerto do pedido inteiro de 11,3% para **64,7%** em pedidos de fora do treino |
| [**FalteiSenai**](https://github.com/VictorBarretoAndrade/FalteiSenai) | Consulta de faltas para estudantes, feita e publicada por iniciativa própria | Top 3 no Google; 605 cliques em 3 meses |

Também: [CatchNet](https://github.com/VictorBarretoAndrade/CatchNet) (apoio à decisão contra furto de energia,
pôster no SIINTEC 2026) e [Quackjudge](https://github.com/VictorBarretoAndrade/Quackjudge) (plataforma de
programação competitiva com juiz online).

## Ferramentas

**IA:** agentes com uso de ferramentas, Anthropic API, AWS Bedrock, Azure AI Foundry, PyTorch, Hugging Face, Ultralytics YOLO  
**Software:** Python, Flask, MySQL, React, TypeScript, C++, pytest, Docker  
**Infra:** Linux, AWS, Azure, clusters de GPU com SLURM, Git

## Agora

- Estágio em Computação de Alto Desempenho (HPC) no SENAI CIMATEC: deep learning para descoberta de fármacos.
- Google Student Ambassador: IA generativa no campus.
