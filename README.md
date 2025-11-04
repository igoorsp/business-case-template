# Business Case — Avaliação de Custos e Modernização do Camunda 7 em OpenShift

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
| **Riscos** | Migração complexa, curva de aprendizado, dependência de fornecedores |

---

## 3. Necessidades e Requisitos da Solução Proposta

- Reduzir o custo de execução e manutenção da solução **Camunda 7** no **OpenShift**.
- Garantir **continuidade operacional** e **suporte corporativo** adequado.
- Alinhar-se à estratégia **cloud-first** e à modernização de aplicações.
- Requisitos técnicos esperados:
  - Escalabilidade automática (autoscaling nativo Kubernetes)
  - Monitoramento centralizado (Prometheus/Grafana)
  - Alta disponibilidade e recuperação automática
  - Compatibilidade com fluxos BPMN existentes

---

## 4. Situação Atual (Baseline)

| Item | Valor | Observações |
|------|--------|-------------|
| Pods | 6 | Camunda + lógica de negócio |
| CPU por Pod | 20m (0,02 vCPU) | Verificar se é request ou limit |
| Memória por Pod | 800–900 MB | Coletar p95 para baseline |
| DB vCores | 16 | Azure Database - General Purpose |
| DB Storage | 1.024 GiB | Uso real a confirmar |
| HA | Ativo (Zona/ZR) | Custo adicional incluso |
| Instâncias/ano | 7.400.000 | Base de cálculo |
| Instâncias/mês | ~616.667 | Média estimada |
| Tarefas médias/instância | - | Query ACT_HL_TASKINST |
| CPU média DB | - | Azure Monitor |
| Storage usado | - | pg_database_size |

---

## 5. Estrutura de Custos

Categorias principais de custo:
- Banco de Dados (vCores, Storage, HA)
- OpenShift (compute, licenciamento, rede)
- Observabilidade (monitoramento, logging, tracing)
- Operação e Segurança (SRE, backups, compliance)
- Overhead administrativo

---

## 6. Custos Conhecidos (Banco)

| Subcomponente | Fórmula | USD/mês |
|----------------|----------|---------|
| Compute | 16 × 59,02 | 944,32 |
| Storage | 1.024 × 0,15 | 153,60 |
| HA | Fixo | 1.101,01 |
| **Total Banco** | **Soma** | **2.202,02 (referência)** |

Os custos restantes (OpenShift, Observabilidade, Operação, Segurança e Backup) serão adicionados após levantamento completo.

---

## 7. Estimativa Provisória (Exemplo Ilustrativo)

**Premissas:**
- Custos adicionais: OpenShift + Operação + Observabilidade + Segurança + Backup + Overhead.
- Estimativa placeholder: **1.000 instâncias = USD 5,19** (será recalculado conforme volume real).
- Base de cálculo: **616.667 instâncias/mês ≈ USD 3.200/mês** (provisório).

**Resumo Parcial de Custo Mensal:**

| Categoria | Valor (USD/mês) | Observações |
|------------|-----------------|-------------|
| Banco de Dados | 2.202,02 | Azure PostgreSQL (HA incluso) |
| OpenShift (Compute + Licença) | 750,00 (estimado) | 6 pods ativos |
| Observabilidade + Segurança | 250,00 (estimado) | Monitoramento, logging, scanning |
| **Total Estimado** | **~3.200,00 USD/mês** | Referência para Business Case |

---

## 8. Análise de Alternativas

O **Camunda 7 Community Edition** encontra-se **obsoleto e sem manutenção ativa**.  
As opções de continuidade exigem **migração para Camunda Enterprise (7 ou 8)** ou substituição por **AWS Step Functions**.

### 8.1 Alternativas Avaliadas

| Alternativa | Descrição | Prós | Contras |
|--------------|------------|------|---------|
| **Camunda 7 Enterprise** | Continuidade com suporte oficial. | Baixo esforço de migração; suporte corporativo. | Custo alto; arquitetura legada. |
| **Camunda 8 Enterprise** | Nova arquitetura Zeebe, cloud-native. | Escalável e moderna; maior integração. | Reescrita de fluxos; custo de licenciamento. |
| **AWS Step Functions** | Solução serverless gerenciada da AWS. | Sem licenciamento; alta escalabilidade; integração nativa AWS. | Reengenharia completa dos fluxos BPMN. |

---

### 8.2 Comparativo Resumido

| Métrica | Camunda 7 Enterprise | Camunda 8 Enterprise | AWS Step Functions |
|----------|----------------------|----------------------|--------------------|
| Esforço de Migração | Baixo | Alto | Alto |
| Custo Inicial | Médio | Alto | Médio |
| Custo Operacional | Alto | Médio | Baixo |
| Licenciamento | Sim | Sim | Não |
| Escalabilidade | Limitada | Alta | Muito Alta |
| Dependência de Infra | Alta (OpenShift) | Média (Kubernetes) | Nenhuma |
| Aderência Cloud-native | Baixa | Alta | Total |
| ROI (3 anos) | 0–50% | ~150% | ~220% |
| Payback | Não aplicável | 2,8 anos | 1,5 anos |

---

## 9. Conclusão e Recomendações

A versão **Camunda 7 Community** está obsoleta.  
As versões **Enterprise (7 ou 8)** garantem suporte e continuidade, porém com custos elevados.  

A **AWS Step Functions** se apresenta como a alternativa mais vantajosa em **custo-benefício**, eliminando licenciamento, simplificando a operação e alinhando-se à estratégia **cloud-native** da empresa.

**Recomendações:**
1. Manter Camunda 7 atual apenas até a definição estratégica (curto prazo, ≤ 12 meses).
2. Conduzir **POC comparativa entre Camunda 8 e Step Functions**.
3. Consolidar a migração para **Step Functions**, caso o custo-benefício e o alinhamento arquitetural sejam confirmados.

---

## 10. Aprovações

| Participante | Assinatura | Data |
|---------------|-------------|------|
| Patrocinador do Projeto | ____________________ | ____/____/2025 |
| Solicitante do Projeto | ____________________ | ____/____/2025 |
