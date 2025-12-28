# Challenge-TelecomX 

# 📡 Projeto Telecom X - Estudo de Cancelamento de Clientes (Churn)

## 🧠 Contexto do Projeto

Este projeto teve como foco analisar a base de clientes da **Telecom X**, com o objetivo de identificar padrões e comportamentos associados ao **cancelamento de contratos**.
A partir de uma análise orientada por dados — envolvendo **tratamento, exploração e visualização das informações** — busquei compreender quais fatores realmente influenciam a decisão de um cliente deixar a empresa. 

A pergunta que norteou todo o estudo foi:
**"Quais características aumentam a probabilidade de churn e em que momento isso ocorre?"**

---

## 🧼 Preparação e Qualidade dos Dados

Antes das análises, foi necessário estruturar e padronizar a base de dados para garantir consistência e confiabilidade nos resultados. As principais ações realizadas foram:

- Importação dos dados originalmente disponibilizados em formato **JSON**.
- Ajustes de tipagem, convertendo colunas numéricas que estavam como texto.
- Padronização de campos categóricos (uso de letras minúsculas, substituição de espaços e normalização dos valores).
- Conversão de variáveis binárias para formato numérico (0 e 1).
- Criação da variável contas_diarias, representando o valor médio cobrado por dia ao cliente.

---

## 📊 Análise Exploratória de Dados (EDA)

A análise exploratória teve como objetivo comparar clientes que **cancelaram** com aqueles que **permaneceram ativos**, buscando padrões relevantes por meio de gráficos e agregações.

---

### ⏱️ Tempo de Permanência x Cancelamento

**Principais observações:**

- Clientes que permaneceram ativos apresentam tempo médio significativamente maior.
- A maior parte dos cancelamentos ocorre nos primeiros meses de contrato, especialmente antes dos 15 meses.
- Após aproximadamente 20 meses, a taxa de churn cai de forma expressiva.

**🔎  Insight::**  
O risco de cancelamento é muito mais alto no início do relacionamento com o cliente.

#### 📌 Implicação prática:
Os **primeiros 3 a 6 meses** são decisivos para ações de onboarding, acompanhamento e retenção.

✅ **💵 Cobrança Total x Cancelamento**:  
- Clientes que cancelaram acumulam um valor total pago consideravelmente menor.
- Aqueles que permanecem ativos tendem a gerar maior receita ao longo do tempo.

📌 **🔎 Insight:**:  
O churn está fortemente ligado à **baixa retenção inicial**, antes que o cliente gere valor significativo para a empresa.

---

### 💰 Valor Mensal x Cancelamento

- Clientes que cancelam possuem, em média, mensalidades mais altas.
- Planos mais caros apresentam maior sensibilidade ao churn quando o valor percebido não é claro.

**📌 Conclusão:**:  
Preço elevado sem entrega proporcional de valor aumenta a probabilidade de cancelamento.

#### 📄 Tipo de Contrato
- Contratos **mensais** concentram a maior taxa de churn.
- Contratos anuais e bienais apresentam maior estabilidade e retenção.

➡️ Quanto maior o prazo do contrato, menor a evasão.

**💳 Forma de Pagamento**:  
- Pagamentos manuais (especialmente **Electronic Check**) estão associados a taxas mais altas de churn.
- Métodos automáticos apresentam maior retenção.

➡️ A facilidade no pagamento influencia diretamente a permanência do cliente.

---

### 🎁 Serviços Adicionais

- Clientes sem serviços complementares (backup, suporte técnico, etc.) cancelam mais.
- A presença de serviços extras contribui para maior percepção de valor.

#### 👨‍👩‍👧 Perfil do Cliente
- Clientes com companheiro(a) e dependentes apresentam menor taxa de cancelamento.
- Perfis individuais tendem a ser mais voláteis.

#### 🌐 Tipo de Internet
- Clientes de **fibra óptica** apresentam maior taxa de churn, apesar da tecnologia superior.

🔎 **Possível explicação:**
Expectativas mais altas em relação à qualidade do serviço.

✅ **👥 Gênero**:  
- Não foi identificada diferença relevante entre gêneros.

➡️ O churn não está relacionado a esse fator.

📌 **📌 Principais Aprendizados**:  
- O cancelamento ocorre majoritariamente nos primeiros meses de contrato.
- Mensalidades mais altas aumentam o risco de churn.
- Contratos longos, pagamento automático e serviços adicionais reduzem a evasão.
- A percepção de valor é tão importante quanto o preço.

---

### 🚀 Recomendações Baseadas nos Dados

- Estimular contratos de maior duração com benefícios iniciais.
- Incentivar o uso de pagamento automático com descontos ou bônus.
- Criar ações específicas para clientes com mensalidades mais altas.
- Oferecer serviços adicionais gratuitos no início do contrato.
- Avaliar a experiência dos clientes de fibra óptica.
- Concentrar esforços de retenção nos primeiros meses do cliente.

➡️ **🛠️ Tecnologias Utilizadas**
- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Google Colab
---

### 🎯 Resultado Esperado

A partir das análises realizadas, espera-se apoiar decisões estratégicas que contribuam para a redução do churn, aumento da retenção de clientes e maior sustentabilidade do negócio.


---
**PROGRAMA ONE - ORACLE NEXT EDUCATION | ALURA | DATA SCIENCE**
