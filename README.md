# Victor Barreto Andrade Gonçalves

Estudante de Engenharia de Computação na Universidade SENAI CIMATEC (Salvador, BA). Treino, avalio e integro
sistemas de IA: LLMs ajustados com LoRA, detectores de visão computacional e agentes com uso de ferramentas.
Tudo com métricas, baselines e testes, e com os limites escritos junto dos resultados.

*Computer Engineering student in Brazil. I fine-tune, evaluate and ship AI systems (LLMs, computer vision,
tool-use agents), always measured against baselines and with the limits written down.*

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-portifolio--one--zeta--47.vercel.app-1F3A5F)](https://portifolio-one-zeta-47.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Victor%20Gon%C3%A7alves-0A66C2)](https://www.linkedin.com/in/victor-barreto-andrade-gon%C3%A7alves-8148872ba/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-VictorGoncalves-FFD21E)](https://huggingface.co/VictorGoncalves)
[![E-mail](https://img.shields.io/badge/E--mail-victorba.goncalves%40gmail.com-555555)](mailto:victorba.goncalves@gmail.com)

## Destaques

- **2º lugar mundial** na BRICS Hi-Tech Future Skills Competition 2026, em IA industrial (final presencial em Ecaterimburgo, Rússia).
- **2º lugar na Grand Final do HACKaSTONE 2026** (Amsterdã), competição mundial de IA agentiva para educação, com o EduBot.
- **Autor principal** de artigo apresentado na Conference AI for Education The Netherlands 2026.
- 6º lugar na Final Nacional do AWS DeepRacer (aprendizado por reforço) e programação competitiva em C++ (Maratona SBC/ICPC).

## Projetos em destaque

| Projeto | O que é | Resultado medido |
|---|---|---|
| [**PedidoJSON PT-BR**](https://github.com/VictorBarretoAndrade/PedidoJSON-PTBR) · [modelo](https://huggingface.co/VictorGoncalves/pedidojson-ptbr-qwen2.5-1.5b-lora) · [dataset](https://huggingface.co/datasets/VictorGoncalves/pedidojson-ptbr-sintetico) | Qwen2.5-1.5B ajustado com LoRA que transforma cardápio + pedido de delivery em português livre em JSON validado, sem inventar produtos | Acerto exato de 11,3% (few-shot) para **64,7%** em 150 pedidos externos; 0% de produtos inventados; treino em menos de 8 GB de VRAM |
| [**CobotSort AI**](https://github.com/VictorBarretoAndrade/BRICS_CobotSort) · [detector](https://huggingface.co/VictorGoncalves/cobotsort-yolo11n-cubes) | Célula robótica simulada (MuJoCo): YOLO11n treinado só com imagens sintéticas, camada de segurança e agente operador com tool use | mAP@50 de **0,991** com iluminação nunca vista (HSV: 0,942); 0 contatos não planejados e 0% de peças na caixa errada em 20 ciclos |
| [**EduBot**](https://github.com/VictorBarretoAndrade/EduBot) | Agente de IA para aprendizagem personalizada (Claude via AWS Bedrock), com guardrails, fallback por regras e aprovação do professor | 2º lugar no HACKaSTONE 2026; API Flask com 67 endpoints e **332 testes** automatizados |
| [**FalteiSenai**](https://github.com/VictorBarretoAndrade/FalteiSenai) | Consulta de faltas para estudantes, feita e publicada por iniciativa própria | Top 3 no Google; 605 cliques e 1,18 mil impressões em 3 meses |

Também: [CatchNet](https://github.com/VictorBarretoAndrade/CatchNet) (apoio à decisão contra perdas não técnicas
de energia, pôster no SIINTEC 2026) e [Quackjudge](https://github.com/VictorBarretoAndrade/Quackjudge)
(plataforma de programação competitiva com juiz online).

## Ferramentas

**IA e ML:** PyTorch, Hugging Face Transformers, PEFT, TRL, Ultralytics YOLO, OpenCV, Pydantic, Anthropic API, AWS Bedrock  
**Software:** Python, C++, SQL, TypeScript, Flask, React, pytest, Docker  
**Infra:** Linux, clusters de GPU com SLURM, AWS, Git

## Agora

- Estágio em Computação de Alto Desempenho (HPC) no SENAI CIMATEC: deep learning para descoberta de fármacos em cluster de GPUs.
- Google Student Ambassador: IA generativa no campus.
