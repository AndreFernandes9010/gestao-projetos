# 📘 Gerenciamento do Tempo do Projeto

> 📌 **Gestão de Projetos** • *Trilha de Conhecimento PMBOK & Metodologias Ágeis*  
> 🧭 [🏠 Início](README.md) • [📋 Conteúdo](#-conteúdo) • [⬅️ Módulo Anterior](05%20-%20Escopo.md) • [Próximo Módulo ➡️](07%20-%20Custos.md)

| 📚 Área de Conhecimento | 🎯 Foco Principal | ⏱️ Leitura Estimada | 📌 Nível |
|:---|:---|:---:|:---:|
| **Tempo / Cronograma (Capítulo 6 PMBOK)** | Planejamento, sequenciamento, estimativas e controle de prazos | ~15 min | Intermediário / Avançado |

---

## 🎯 Objetivo

Compreender como estruturar, estimar, desenvolver e controlar o cronograma de um projeto, garantindo o cumprimento dos prazos acordados com uso otimizado de recursos.

Ao final deste módulo, você será capaz de:
- Identificar as atividades do projeto a partir dos pacotes de trabalho da EAP.
- Sequenciar atividades com o **Método do Diagrama de Precedência (PDM)**.
- Aplicar técnicas de estimativa de duração (**Análoga, Paramétrica e PERT**).
- Identificar o **Caminho Crítico (CPM)** e calcular folgas livres e totais.
- Empregar técnicas de compressão de cronograma (**Crashing** e **Fast Tracking**).

---

## 🗺️ Conteúdo

| # | Conteúdo | Principais conceitos |
|:---:|:---|:---|
| 1️⃣ | O que é Gerenciamento do Tempo? | Finalidade, importância e visão temporal |
| 2️⃣ | Definição das Atividades | Decomposição dos pacotes de trabalho em tarefas |
| 3️⃣ | Sequenciamento das Atividades | Precedências, dependências e diagrama de rede |
| 4️⃣ | Tipos de Dependência e Relações | Término-Início, Início-Início, Avanços e Esperas |
| 5️⃣ | Estimativa de Recursos | Pessoas, equipamentos, materiais e infraestrutura |
| 6️⃣ | Estimativa de Duração das Atividades | Análoga, Paramétrica e Estimativa Três Pontos (PERT) |
| 7️⃣ | O Método do Caminho Crítico (CPM) | Identificação do caminho crítico e folgas |
| 8️⃣ | Nivelamento e Suavização de Recursos | Ajuste de sobrecargas e distribuição de trabalho |
| 9️⃣ | Técnicas de Compressão de Cronograma | *Crashing* (adição de recursos) e *Fast Tracking* (paralelismo) |
| 🔟 | Linha de Base do Cronograma e Controle | Acompanhamento, medição de desvios e ações corretivas |

---

# 1️⃣ O que é Gerenciamento do Tempo?

O **Gerenciamento do Tempo do Projeto** inclui os processos necessários para gerenciar o término pontual do projeto.

O tempo é uma restrição inflexível: **tempo não utilizado não pode ser armazenado**. Um atraso no cronograma quase invariavelmente acarreta aumento de custos, perda de oportunidade ou insatisfação dos clientes.

---

# 2️⃣ Definição das Atividades

A definição das atividades parte dos **Pacotes de Trabalho** definidos no nível mais baixo da EAP:
- Na **EAP**, os pacotes de trabalho são orientados a **produtos/entregas** (substantivos).
- Na **Lista de Atividades**, o trabalho é dividido nas ações necessárias para construir essas entregas (verbos de ação).

> [!NOTE]
> Cada atividade identificada deve conter um **identificador único**, uma **descrição do escopo do trabalho** e seus **atributos** (predecessoras, sucessoras, restrições de data).

---

# 3️⃣ Sequenciamento das Atividades

O sequenciamento consiste em identificar e documentar os relacionamentos lógicos entre as atividades do projeto.

O método padrão é o **Diagrama de Redes do Cronograma**, que ilustra a ordem em que as atividades devem ocorrer.

---

# 4️⃣ Tipos de Relações de Precedência (PDM)

No **Método do Diagrama de Precedência (PDM)**, as atividades são representadas por nós (caixas) ligados por setas:

| Relação | Sigla | Descrição | Exemplo |
|:---|:---:|:---|:---|
| **Término para Início** | **TI** | A atividade B só pode iniciar após o término da atividade A. *(Mais comum)* | A: Construir fundação → B: Levantar paredes. |
| **Início para Início** | **II** | A atividade B só pode iniciar após o início da atividade A. | A: Instalar cabeamento → B: Testar conectividade simultaneamente. |
| **Término para Término** | **TT** | A atividade B só pode terminar após o término da atividade A. | A: Escrever documentação → B: Revisar e aprovar texto final. |
| **Início para Término** | **IT** | A atividade B só pode terminar após o início da atividade A. *(Raro)* | O novo sistema só pode ser desligado quando o suporte 24h assumir. |

### ⏳ Antecipações (*Leads*) e Esperas (*Lags*):
- **Antecipação (*Lead*):** Aceleração da sucessora (ex: começar a pintar a parede 2 dias antes do gesso secar completamente).
- **Espera (*Lag*):** Tempo de espera obrigatório sem trabalho ativo (ex: esperar 7 dias para a cura do concreto antes de erguer a laje).

---

# 5️⃣ Estimativa de Recursos das Atividades

Consiste em prever os tipos e as quantidades de materiais, pessoas, equipamentos e suprimentos necessários para realizar cada atividade.

Essa análise alimenta a matriz de recursos e determina a produtividade esperada da equipe.

---

# 6️⃣ Estimativa de Duração das Atividades

Existem quatro métodos consagrados para estimar prazos:

### 1. Estimativa Análoga (Top-down)
- Usa a duração real de projetos anteriores semelhantes.
- **Vantagem:** Rápida e barata.
- **Desvantagem:** Menor precisão.

### 2. Estimativa Paramétrica
- Usa uma relação estatística entre dados históricos e variáveis do projeto.
- **Exemplo:** Se a equipe assenta 15 m² de piso por hora, 300 m² levarão 20 horas de trabalho.

### 3. Estimativa de Três Pontos (PERT)
Reduz o risco ao considerar a incerteza estatística através de três cenários:
- **O:** Cenário Otimista
- **M:** Cenário Mais Provável
- **P:** Cenário Pessimista

$$\text{Duração Esperada (TE)} = \frac{O + 4M + P}{6}$$

$$\text{Desvio Padrão} = \frac{P - O}{6}$$

### 4. Estimativa *Bottom-up*
- Agrega as estimativas dos níveis inferiores e detalhados de cada tarefa para compor a duração total.

---

# 7️⃣ O Método do Caminho Crítico (CPM)

O **Caminho Crítico** é a sequência de atividades no diagrama de rede que representa o **caminho mais longo** através do projeto, determinando a **menor duração total possível** para a conclusão da empreitada.

```text
       ┌─── Atividade B (5d) ───┐
       │                        ▼
Início ┼─── Atividade A (3d) ───┼─── Atividade D (4d) ─── Fim
       │                        ▲
       └─── Atividade C (2d) ───┘
```

> [!IMPORTANT]
> - Atividades no **Caminho Crítico** possuem **Folga Zero** ($\text{Folga} = 0$).
> - Qualquer atraso em uma atividade do caminho crítico **atrasa diretamente a entrega final do projeto**.

### 📊 Conceito de Folga:
- **Folga Total (*Total Float*):** Tempo que uma atividade pode atrasar sem atrasar a data final do projeto.
- **Folga Livre (*Free Float*):** Tempo que uma atividade pode atrasar sem atrasar o início mais cedo de sua sucessora imediata.

---

# 8️⃣ Nivelamento e Suavização de Recursos

- **Nivelamento de Recursos (*Resource Leveling*):** Ajusta as datas de início e término quando os recursos foram superalocados (ex: uma pessoa alocada para trabalhar 16h em um mesmo dia). Frequentemente altera a data final do projeto.
- **Suavização de Recursos (*Resource Smoothing*):** Ajusta as atividades dentro dos limites de suas folgas livres e totais, sem alterar a data final do projeto.

---

# 9️⃣ Técnicas de Compressão de Cronograma

Quando a data planejada ultrapassa a data prometida, utilizam-se duas estratégias principais de aceleração:

| Técnica | O que faz? | Impacto Principal | Risco Associado |
|:---|:---|:---:|:---:|
| **Crashing (Compressão)** | Alocação de recursos extras nas tarefas do caminho crítico (horas extras, contratação adicional). | Aumento de **Custos**. | Curva de rendimentos decrescentes e complexidade de coordenação. |
| **Fast Tracking (Paralelismo)** | Realização em paralelo de atividades que normalmente seriam executadas em sequência. | Sem custo direto imediato. | Aumento severo de **Riscos** e risco iminente de retrabalho. |

---

# 🔟 Linha de Base do Cronograma e Controle

A **Linha de Base do Cronograma** é a versão aprovada do modelo de cronograma aceita pelas partes interessadas.

### 📈 Controle e Monitoramento:
- **Gantt Chart (Gráfico de Barras):** Permite visualização intuitiva das datas planejadas contra as realizadas.
- **Marcos (*Milestones*):** Eventos de duração zero que marcam conquistas relevantes (ex: "Contrato Assinado", "Testes de Carga Homologados").
- **Ações Corretivas:** Revisão do sequenciamento, injeção de horas de esforço ou renegociação formal de prazos.

---

# 📌 Resumo dos Conceitos

| Conceito | Definição |
|:---|:---|
| 📅 Cronograma | Modelo integrado que vincula atividades, datas, dependências e recursos. |
| 🔀 Diagrama de Rede | Esquema visual que mostra a sequência lógica e dependências das tarefas. |
| ⚡ Caminho Crítico | Sequência mais longa de atividades interdependentes que dita a duração total do projeto. |
| ⏱️ Folga Total | Margem de tempo que uma atividade pode atrasar sem atrasar o projeto como um todo. |
| 🏎️ Fast Tracking | Execução paralela de atividades originalmente sequenciais para encurtar prazos. |
| 💰 Crashing | Injeção de recursos adicionais para reduzir a duração das atividades críticas. |

---

# 🧠 Para lembrar

> **O caminho crítico dita o tempo mínimo de conclusão do projeto: qualquer atraso nele é um atraso no projeto.**

> **Atividades críticas possuem folga igual a zero.**

> **A EAP foca no QUE será entregue; o Cronograma foca em QUANDO e QUEM executará.**

> **Compressão aumenta custos (*Crashing*); paralelismo aumenta riscos de retrabalho (*Fast Tracking*).**

---

### 🧭 Navegação da Trilha
| ⬅️ Módulo Anterior | 🏠 Hub Central | ➡️ Próximo Módulo |
|:---|:---:|---:|
| [05 - Escopo](05%20-%20Escopo.md) | [Índice Geral](README.md) | [07 - Custos](07%20-%20Custos.md) |
