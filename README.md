# 📘 Miniguia de Estudos: Manufatura Aditiva e Impressão 3D

## 🎯 Contexto e Objetivos
Este projeto foi desenvolvido para o desafio da DIO sobre Inteligência Artificial com **NotebookLM**. Como Engenheiro da Computação em formação e entusiasta que construiu sua própria impressora 3D, utilizei esta ferramenta para consolidar conhecimentos técnicos sobre o ecossistema RepRap e a moderna Bambu Lab A1, focando em otimização de processos e solução de problemas.

## 📚 Curadoria de Fontes
Para alimentar a base de conhecimento da IA, foram utilizadas as seguintes fontes:
1. [Conceitos Básicos de Impressão 3D](https://www.filamentos3dbrasil.com.br/blog/posts/como-funciona-a-impressora-3d-502ac03ca90a/) - Entendimento do fluxo de trabalho inicial.
2. [Manual Bambu Lab A1 Mini](https://maker.artbox3d.com.br/manuais-em-portugues-impressoras-bambu-lab-a1mini/) - Referência de hardware moderno e calibrações de ponta.
3. [Wiki RepRap - FDM](https://reprap.org/wiki/RepRap/pt) - Base histórica e técnica sobre impressoras autorreplicáveis.

## 🧠 Engenharia de Prompts e "Cicatrizes"
Documentação do processo de interação com a IA para extrair dados técnicos precisos:

* **Prompt Inicial:** *"Faça um resumo sobre Impressão 3D."*
* **Problema (Cicatriz):** A resposta foi genérica demais e não diferenciou tecnologias (FDM/SLA) ou detalhes de hardware que eu precisava.
* **Prompt de Ouro (Ajustado):** *"Com base nos sites e arquivos, defina detalhadamente como funciona a lógica e o funcionamento de impressão 3D FDM utilizando principalmente o manual da A1."*
* **Resultado:** A IA passou a focar em calibração térmica, velocidade de bico e materiais específicos, entregando um valor técnico real.

---

## 🛠️ Miniguia de Estudo (Entrega Final)

### 📝 Resumo Estruturado: Desafios e Soluções
Com base na análise das fontes, os principais desafios operacionais na impressão 3D são:

1.  **Configuração de Materiais:** Cada filamento (PLA, ABS, PETG) reage de forma diferente ao calor.
    * *Solução:* Ajuste rigoroso da temperatura do bico (Hotend) e da mesa (Bed) antes de iniciar a fabricação.
2.  **Resfriamento e Acabamento:** Remover a peça precocemente pode causar empenamento (warping).
    * *Solução:* Resfriamento total na plataforma e pós-processamento cuidadoso (remoção de suportes e lixamento).
3.  **Seleção de Equipamento:** Escolher máquinas que permitam evolução técnica.
    * *Solução:* Avaliar a facilidade de manutenção e a diversidade de materiais suportados pela impressora (como no exemplo da Bambu Lab A1).

### 📖 Glossário Técnico
* **Fabricação Aditiva:** Processo de construção de objetos digitais camada por camada.
* **FDM (Fused Deposition Modeling):** Tecnologia que utiliza filamentos termoplásticos fundidos.
* **SLA (Stereolithography):** Tecnologia de alta resolução que utiliza resina líquida curada por luz UV.
* **Arquivo STL:** Formato que descreve a geometria tridimensional da peça para o software fatiador.
* **RepRap:** Projeto de código aberto de máquinas autorreplicáveis (impressoras que imprimem a si mesmas).

### ⚡ Sugestões de Revisão (Prompts Prontos)
Use estes prompts no NotebookLM para testar seu conhecimento:
1. *"Quais as diferenças fundamentais de mecânica entre os processos FDM e SLA?"*
2. *"Como o projeto RepRap mudou a indústria de manufatura pessoal?"*
3. *"Qual filamento é mais indicado para peças mecânicas que exigem resistência térmica?"*

---
✨ **Dica de Portfólio:** Este guia foi estruturado para demonstrar competência em curadoria de dados técnicos e aplicação prática de IA Generativa.
