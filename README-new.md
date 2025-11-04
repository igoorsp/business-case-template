# Modelo de Business Case  
Avaliação de Custos e Modernização do Camunda 7 em OpenShift  

---

## 1. Objetivos deste documento  

Determinar a viabilidade econômica e técnica da solução **Camunda 7**, atualmente implantada em **OpenShift**, classificando-a dentro do portfólio de projetos da empresa.  

O objetivo é identificar alternativas de menor custo e maior eficiência operacional, alinhadas à estratégia corporativa de **modernização** e **redução do TCO (Total Cost of Ownership)**.  

---

## 2. Descrição do Projeto  

| Campo | Descrição |
|--------|------------|
| **Nome do Projeto** | Avaliação de Custo e Modernização do Camunda 7 |
| **Data de Início Desejada** | Janeiro/2025 |
| **Necessidades** | Reduzir custos de infraestrutura e operação; garantir escalabilidade e suporte contínuo |
| **Metas** | Reduzir em XX% o custo mensal total; simplificar upgrades; aumentar disponibilidade |
| **Escopo** | Analisar cenário atual, propor alternativas, comparar custos e recomendar plano de ação |
| **Riscos** | Migração complexa, curva de aprendizado em novas tecnologias, dependência de fornecedores |

---

## 3. Necessidades a serem atendidas e requisitos da solução proposta  

- Reduzir o custo de execução e manutenção da solução Camunda 7 no OpenShift.  
- Garantir continuidade operacional e suporte corporativo adequado.  
- Aderência à estratégia de **cloud-first**, modernização de aplicações e redução de custos.  
- Requisitos técnicos esperados:  
  - Escalabilidade automática (autoscaling nativo Kubernetes);  
  - Monitoramento centralizado (Prometheus/Grafana);  
  - Alta disponibilidade e recuperação automática;  
  - Compatibilidade com fluxos BPMN existentes.  

---

## 4. Análise de Alternativas  

| Alternativa | Descrição | Prós | Contras |
|--------------|------------|------|---------|
| **A. Manter Camunda 7 no OpenShift** | Continuar a operação atual, otimizando apenas custos de infraestrutura. | Sem migração; reaproveitamento de fluxos; zero impacto imediato. | Custo alto; stack legada; dependência de manutenção manual. |
| **B. Migrar para Camunda 8 (Self-Managed)** | Implantar Camunda 8 em cluster Kubernetes (EKS ou OpenShift). | Arquitetura moderna; cloud-native; escalabilidade. | Migração de fluxos; curva de aprendizado; novos custos de licenciamento. |
| **C. Camunda 8 SaaS (Camunda Cloud)** | Utilizar o serviço SaaS oficial da Camunda. | Redução de carga operacional; manutenção terceirizada; disponibilidade garantida. | Custos em moeda estrangeira; dependência de fornecedor. |
| **D. Alternativas Open Source (Flowable, Temporal)** | Substituir o motor BPM por alternativa open-source. | Elimina licenciamento; maior autonomia técnica. | Esforço alto de migração; menor maturidade e suporte. |

---

### 4.1 Alternativa A — Manter Camunda 7 no OpenShift  

| Item | Valor Estimado |
|------|----------------|
| Investimento Inicial | R$ 0 |
| Custo Operacional Anual | R$ XXX.000 |
| Benefício Líquido (4 anos) | R$ –YYY.000 |
| Payback | Não aplicável |
| ROI Estimado | Negativo |

Conclusão: alternativa de baixo risco, mas sem benefícios financeiros de médio prazo.  

---

### 4.2 Alternativa B — Migrar para Camunda 8 (Self-Managed)  

| Item | Valor Estimado |
|------|----------------|
| Investimento Inicial | R$ XXX.000 |
| Economia Anual | R$ YY.000 |
| Benefício Líquido (4 anos) | R$ ZZZ.000 |
| Payback | 2,5 anos |
| ROI Estimado | 180% |

Conclusão: alternativa de maior benefício financeiro, com necessidade de mitigação de riscos de migração.  

---

### 4.3 Exemplo de Análise Comparativa  

| Métrica | Alternativa A | Alternativa B | Alternativa C |
|----------|----------------|----------------|----------------|
| Investimento Inicial | R$ 0 | R$ XXX.000 | R$ YYY.000 |
| Economia Anual | — | R$ YY.000 | R$ XX.000 |
| Benefício Líquido (4 anos) | R$ –YYY.000 | R$ ZZZ.000 | R$ QQQ.000 |
| Payback (anos) | — | 2,5 | 3,0 |
| ROI | — | 180% | 150% |

---

## 5. Alternativa Selecionada  

**Alternativa B — Migração para Camunda 8 (Self-Managed)**  

Justificativa:  
- Melhor equilíbrio entre custo, benefício e controle operacional;  
- Redução de custos em médio prazo (licenciamento e operação);  
- Alinhamento com a estratégia de modernização e arquitetura cloud-native;  
- Retorno financeiro positivo (ROI aproximado de 180%).  

---

## 6. Indicadores de sucesso do projeto  

| Indicador | Meta | Método de Medição |
|------------|------|-------------------|
| Redução de Custo Total | ≥ XX % | Comparativo financeiro pós-implantação |
| Disponibilidade da Plataforma | ≥ 99,5 % | Monitoramento via Prometheus/Grafana |
| Tempo de Deploy | ≤ 15 min | Pipeline CI/CD |
| Satisfação dos Usuários Internos | ≥ 8/10 | Pesquisa interna trimestral |

---

## 7. Previsão das Principais Entregas  

| Entrega | Data Estimada | Responsável |
|----------|----------------|--------------|
| Diagnóstico do ambiente atual | 20/01/2025 | Arquitetura |
| Estudo de alternativas e POC | 10/02/2025 | Engenharia |
| Apresentação do Business Case | 25/02/2025 | Arquitetura / PMO |
| Implantação da alternativa aprovada | 30/04/2025 | DevOps |
| Avaliação de resultados | 30/06/2025 | Finanças / TI |

---

## 8. Partes Interessadas  

| Parte | Papel | Interesse |
|--------|--------|------------|
| Patrocinador do Projeto | Diretor de Tecnologia | Garantir eficiência operacional e ROI positivo |
| Equipe de Arquitetura | Responsável técnico | Validar aderência às diretrizes corporativas |
| Engenharia e DevOps | Implementação | Garantir estabilidade e automação do pipeline |
| Finanças | Avaliador econômico | Confirmar economia e retorno do investimento |
| Usuários de Negócio | Consumidores da plataforma BPM | Obter maior disponibilidade e performance |

---

## 9. Orçamento e Estimativa dos Esforços  

| Recurso | Perfil | Carga Estimada | Custo |
|----------|--------|----------------|-------|
| Arquiteto de Soluções | Sênior | 80h | R$ XX.000 |
| Engenheiro DevOps | Pleno | 120h | R$ YY.000 |
| Analista de Negócio | Pleno | 40h | R$ ZZ.000 |
| **Total Estimado** |   | 240h | **R$ XXX.000** |

---

## Aprovações  

| Participante | Assinatura | Data |
|---------------|-------------|------|
| Patrocinador do Projeto | ____________________ | ____/____/2025 |
| Solicitante do Projeto | ____________________ | ____/____/2025 |

---

**Observação:**  
Este documento segue o modelo corporativo de Business Case, baseado nas práticas da Thinkerest Consultoria e nos padrões de arquitetura empresarial.  

