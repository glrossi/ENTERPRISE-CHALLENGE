# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
<a href="https://www.fiap.com.br/">
  <img src="assets/logo-fiap.png" 
       alt="FIAP - Faculdade de Informática e Administração Paulista" 
       width="40%">
</a>
</p>

<br>

# CMA — Centro Inteligente de Monitoramento de Ativos Rodoviários (Motiva)
### Enterprise Challenge — Sprint 01

## 👨‍🎓 Integrante: 
- <a href="https://github.com/glrossi">Guilherme Laudares Rossi</a> — RM562350 *(Projeto Individual — Ciência da Computação)*

---

## 📜 Descrição

Este repositório documenta a **Sprint 01** do **Enterprise Challenge (Motiva)**, cujo foco é a pesquisa, modelagem de dados e definição da arquitetura do **Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA)**.

Na operação de rodovias administradas pela Motiva, equipamentos de campo (ITS — *Intelligent Transportation Systems*) como câmeras (CFTV), painéis de mensagens variáveis (PMV), sensores de tráfego (SAT), estações meteorológicas (SCA) e totens de emergência (Callbox) geram telemetria contínua. Hoje, esses registros ficam fragmentados entre diferentes planilhas e sistemas, gerando fadiga de alarmes irrelevantes e dificultando a identificação de degradações silenciosas antes que o equipamento pare em um trecho crítico.

O objetivo desta solução é centralizar esses dados, calcular um **Índice de Saúde ($IS$)** objetivo (de 0 a 100) e cruzá-lo com a criticidade operacional da via para gerar recomendações rastreáveis de **manutenção preditiva**.

---

### 1. Frente 1 — Contexto Operacional e Estratégias de Manutenção

#### 1.1. Ecossistema Tecnológico Rodoviário
* **CFTV (Circuito Fechado de Televisão):** Câmeras PTZ (*Pan-Tilt-Zoom*) para monitoramento visual em tempo real, validação de incidentes e apoio ao despacho de viaturas de resgate.
* **PMV (Painéis de Mensagens Variáveis):** Pórticos eletrônicos que comunicam alertas dinâmicos aos motoristas (obras, bloqueios, neblina, desvios), atuando na prevenção de colisões.
* **SAT (Sistemas de Análise de Tráfego):** Sensores (laços indutivos no asfalto ou radares) que contabilizam volume veicular, porte dos veículos e velocidade média por faixa.
* **SCA (Estações Meteorológicas):** Sensores ambientais que monitoram pluviosidade, vento, temperatura da pista e visibilidade.
* **Callbox (Dispositivos de Emergência):** Totens de comunicação direta no acostamento, essenciais para pedidos de socorro em trechos sem sinal celular.

#### 1.2. Trade-offs entre Modelos de Manutenção

| Abordagem | Dinâmica de Operação | Vantagens | Limitações na Operação Rodoviária |
| :--- | :--- | :--- | :--- |
| **Corretiva** | Atuação apenas **após** a falha ou parada do equipamento. | Zero custo de análise prévia. | Alto risco à segurança viária, multas contratuais por indisponibilidade e deslocamento emergencial caro. |
| **Preventiva** | Baseada em **calendário fixo** (ex.: revisão semestral), independente do estado real. | Reduz falhas súbitas frente à corretiva. | *Overhead* de manutenção (troca de peças íntegras) e risco de falha entre ciclos agendados. |
| **Preditiva (Foco CMA)** | Baseada na **telemetria contínua** e tendências de degradação. | Otimiza rotas das equipes, reduz custos e antecipa falhas críticas. | Exige pipeline de ingestão de dados, histórico estruturado e regras de diagnóstico. |

#### 1.3. Aprofundamento (Opção A) — Análise Técnica de Três Ativos Críticos

| Ativo | Função Principal | Falhas Comuns | Telemetria Monitorada | Consequência da Indisponibilidade |
| :--- | :--- | :--- | :--- | :--- |
| **PMV** | Alertar motoristas sobre riscos imediatos na pista. | Queima de módulos de LED, superaquecimento interno, falha de fonte, queda de link. | Temperatura do gabinete (°C), tensão (V), status dos módulos LED, perda de pacotes (`ping`) e contagem de *reboots*. | **Crítica:** Falta de aviso prévio antes de retenções ou acidentes, elevando o risco de engavetamentos. |
| **CFTV** | Monitoramento visual contínuo e validação de ocorrências. | Travamento do motor *Pan-Tilt*, condensação na lente, falha no *encoder* ou queda de fibra/rádio. | Taxa de quadros (FPS), latência de rede (ms), umidade interna, corrente do motor e logs de *video loss*. | **Alta:** Criação de "pontos cegos" na malha, atrasando o acionamento de ambulâncias e guinchos. |
| **SAT** | Medição de volume, velocidade e classificação de tráfego. | Descalibração de sensores, rompimento de laço indutivo ou sujeira no radar. | Fluxo horário vs. média histórica, velocidade média registrada e erros de leitura/comunicação. | **Média/Alta:** Perda de visibilidade estatística para detecção precoce de congestionamentos. |

#### 1.4. Aprofundamento (Opção C) — Cenários Operacionais (Base: PMV em Trecho de Serra)
1. **Cenário Normal:** Temperatura interna de 32°C (limite nominal: 55°C), 100% dos LEDs ativos, latência de 18ms e zero alarmes nos últimos 30 dias. *Ação:* Monitoramento passivo contínuo.
2. **Cenário de Atenção (Degradação):** O painel exibe mensagens normalmente, mas os logs registram picos de 51°C à tarde (obstrução no filtro de ar) e 4 reinicializações espontâneas na semana. *Ação:* Gerar alerta preditivo para limpeza e revisão na próxima rota programada, antes da queima da fonte.
3. **Cenário Crítico:** Falha de comunicação com 40% dos módulos de LED (mensagem ilegível) e perda de pacotes acima de 25%. *Ação:* Despacho imediato de equipe técnica (`P1`) e viatura de apoio para sinalização provisória no trecho.

---

### 2. Frente 2 — Base Técnica, Dados e Índice de Saúde ($IS$)

#### 2.1. Aprofundamento (Opção A) — Estruturação dos Registros
Para unificar os dados dispersos, cada ativo é modelado como um objeto JSON / registro relacional padronizado:

```json
{
  "id_ativo": "PMV-BR116-KM42",
  "tipo": "PMV",
  "localizacao": {
    "rodovia": "BR-116",
    "km": 42.5,
    "sentido": "Sul"
  },
  "criticidade_via": 3,
  "telemetria_atual": {
    "qtd_alarmes_7d": 5,
    "perda_pacotes_pct": 10.0,
    "dias_sem_manutencao": 130
  },
  "diagnostico": {
    "indice_saude": 58.0,
    "status_operacional": "Atenção",
    "prioridade": "P2"
  }
}
```

#### 2.2. Estruturas de Dados, Busca e Ordenação
* **Armazenamento e Busca $O(1)$:** Utilização de tabelas *hash* (dicionários Python indexados por `id_ativo`) para acesso instantâneo $O(1)$ ao inspecionar um equipamento no painel, além de filtragem linear por `tipo` ou `criticidade_via`.
* **Ordenação (`Timsort`):** Aplicação de `sorted()` ($O(n \log n)$) com chave composta: ordem **crescente pelo `indice_saude`** (piores ativos no topo) e desempate em ordem **decrescente pela `criticidade_via`**.
* **Processamento:** Laços (`for`) para varredura periódica de telemetria, funções modularizadas (`calcular_saude()`, `classificar_risco()`) e estruturas condicionais (`if/elif/else`) baseadas em limiares técnicos.

#### 2.3. Aprofundamento (Opção C) — Modelo Matemático do Índice de Saúde ($IS$)
O **$IS$** opera em escala de **0 a 100**, partindo de 100 pontos e descontando penalidades aditivas com tetos (*caps*) individuais para evitar distorção por uma única métrica:

$$IS = \max\Big(0,\; 100 - (P_{alarmes} + P_{rede} + P_{desgaste})\Big)$$

* **Penalidade por Alarmes ($P_{alarmes}$):** $\min(40,\; QtdAlarmes7d \times 4)$
* **Penalidade por Rede ($P_{rede}$):** $\min(35,\; PerdaPacotes \times 1.2)$
* **Penalidade por Tempo sem Manutenção ($P_{desgaste}$):** Tolerância de 90 dias; após isso, desconta 2,5 pontos a cada 10 dias excedentes:

$$P_{desgaste} = \min\Big(25,\; \max\Big(0,\; \frac{DiasSemManutencao - 90}{10} \times 2.5\Big)\Big)$$
**Faixas:** `80.0–100.0` (Normal) | `50.0–79.9` (Atenção) | `0.0–49.9` (Crítico)

| ID do Ativo | Alarmes (7d) | Perda Pacotes | Dias s/ Manut. | Penalidades ($P_{al} + P_{rd} + P_{dg}$) | $IS$ Final | Status |
| :--- | :---: | :---: | :---: | :--- | :---: | :--- |
| `SAT-SP280-KM15` | 1 | 1.0% | 60 | $4.0 + 1.2 + 0.0 = 5.2$ | **94.8** | **Normal** |
| `PMV-BR116-KM42` | 5 | 10.0% | 130 | $20.0 + 12.0 + 10.0 = 42.0$ | **58.0** | **Atenção** |
| `CFTV-BR040-KM88` | 9 | 25.0% | 210 | $36.0 + 30.0 + 25.0 = 91.0$ | **9.0** | **Crítico** |

---

### 3. Frente 3 — Arquitetura, Regras de Decisão e Painel Operacional

#### 3.1. Aprofundamento (Opção C) — Arquitetura da Solução
A solução foi estruturada em **quatro camadas desacopladas**, representadas no diagrama abaixo:

```mermaid
flowchart LR
    subgraph C1 ["1. Ingestão de Dados"]
        A1[Logs de Campo: CFTV, PMV, SAT, SCA, Callbox]
        A2[Histórico de OS e Planilhas]
    end

    subgraph C2 ["2. Processamento & Dados"]
        B1[Limpeza e Padronização JSON]
        B2[Cálculo do Índice de Saúde - IS]
        B3[(Base Temporal / Hash Map)]
    end

    subgraph C3 ["3. Inteligência & Decisão"]
        D1[Matriz de Risco: IS x Criticidade]
        D2[Regressão Linear: Tendência]
    end

    subgraph C4 ["4. Visualização CCO"]
        E1[Dashboard Interativo]
        E2[Mapa + Fila P1..P5 + Gráficos]
    end

    A1 & A2 --> B1 --> B2 --> B3
    B3 --> D1 & D2
    D1 & D2 --> E1 --> E2
```

1. **Camada de Ingestão:** Coleta logs de telemetria dos equipamentos de campo e históricos de manutenção.
2. **Camada de Processamento e Armazenamento:** Limpeza de dados, padronização JSON, persistência temporal e cálculo do $IS$.
3. **Camada de Inteligência e Decisão:** Cruza o $IS$ com a criticidade da via (Matriz de Risco) e projeta tendências via Regressão Linear.
4. **Camada de Visualização (Dashboard):** Interface web para operadores do CCO visualizarem alertas priorizados, mapa e gráficos.

#### 3.2. Aprofundamento (Opção A) — Matriz de Priorização Operacional

| Condição ($IS$) | Criticidade 1 (Baixo Fluxo) | Criticidade 2 (Fluxo Médio) | Criticidade 3 (Trecho Crítico / Serra / Túnel) |
| :--- | :--- | :--- | :--- |
| **Normal ($\ge 80$)** | **P5 — Monitorar** | **P5 — Monitorar** | **P4 — Monitorar** |
| **Atenção ($50 - 79.9$)** | **P4 — Inspecionar** (Ronda mensal) | **P3 — Programar Manutenção** (Até 15 dias) | **P2 — Manutenção Preditiva** (Até 72h) |
| **Crítico ($< 50$)** | **P3 — Programar Manutenção** (Até 7 dias) | **P2 — Priorizar Atendimento** (Até 24h) | **P1 — Emergência Imediata** (+ Contingência) |

* **Aplicação nos exemplos:** `SAT-SP280-KM15` $\rightarrow$ **P5** | `PMV-BR116-KM42` $\rightarrow$ **P2 (Preditiva em até 72h)** | `CFTV-BR040-KM88` $\rightarrow$ **P1 (Emergência)**.

#### 3.3. Inteligência Artificial (Regressão Linear) e Proposta do Painel Operacional
* **Previsão de Degradação:** Utilização de **Regressão Linear Simples** ($IS(t) = a \cdot t + b$) sobre o histórico diário do $IS$. Se um equipamento possui $IS = 74$ hoje e taxa de degradação $a = -1.5\text{ pts/dia}$, o modelo projeta que o estado crítico ($IS = 50$) será atingido em **16 dias**, antecipando a ordem de serviço.
* **Wireframe Estrutural do Dashboard (CCO):**

```text
+-----------------------------------------------------------------------------------+
|  CMA - MOTIVA | Centro Inteligente de Monitoramento de Ativos   [Filtro: Rodovia] |
+-----------------------------------------------------------------------------------+
|  [ Ativos: 1.240 ]   [ Disponibilidade: 97.4% ]   [ Críticos P1/P2: 14 ]          |
+-----------------------------------------+-----------------------------------------+
|  MAPA GEORREFERENCIADO DA MALHA         |  FILA DE PRIORIZAÇÃO (ORDENADA)         |
|                                         |  -------------------------------------  |
|   (Verde) SAT-SP280-KM15 [IS: 94.8]     |  1. [P1] CFTV-BR040-KM88 | IS: 9.0      |
|      \                                  |     -> Ação: Atendimento Imediato       |
|       (Amarelo) PMV-BR116-KM42 [58.0]   |  2. [P2] PMV-BR116-KM42  | IS: 58.0     |
|          \                              |     -> Previsão falha IA: 16 dias       |
|           (Vermelho) CFTV-BR040 [9.0]   |  3. [P5] SAT-SP280-KM15  | IS: 94.8     |
+-----------------------------------------+-----------------------------------------+
|  TENDÊNCIA DE SAÚDE (REGRESSÃO LINEAR) - Ativo Selecionado: PMV-BR116-KM42        |
|  100 | *                                                                          |
|   75 |   *   *                                                                    |
|   50 |-----------*--- . . . (Limiar Crítico em ~16 dias)                          |
|   25 |                  . . .                                                     |
|    0 +------------------------------------------------------------------------->  |
|       D-30      D-20      D-10      Hoje      D+10      D+20                      |
+-----------------------------------------------------------------------------------+
```

---

## 📁 Estrutura de pastas 

Abaixo encontra-se a organização prevista para o repositório ao longo das Sprints:

* **`assets/`** Contém recursos visuais institucionais (como o logotipo da FIAP).
* **`data/`** Armazenará as bases de dados simuladas e históricas de telemetria dos equipamentos (`ativos_simulados.csv` / `.json` a serem gerados na Sprint 02).
* **`docs/`** Centraliza a documentação técnica complementar e especificações de negócio.
* **`notebooks/`** Destinado a *Jupyter Notebooks* para análise exploratória, calibração dos pesos do Índice de Saúde e testes de Regressão Linear.
* **`src/`** Conterá o código-fonte da solução na Sprint 02 (motor de cálculo do $IS$, regras de priorização e interface web em Streamlit).
* **`README.md`** Guia principal de pesquisa, documentação arquitetural e contextualização do projeto.

---

## 📎 Links e Observações

### 🔗 Links do Projeto

* **[Repositório GitHub — CMA Motiva](https://github.com/glrossi/ENTERPRISE-CHALLENGE)** - Repositório central de documentação e desenvolvimento do Enterprise Challenge.

### 🧠 Decisões Técnicas

> * **Diagramas em Código (Mermaid & ASCII):** Optei por modelar a arquitetura utilizando Mermaid nativo do GitHub e o wireframe em estrutura ASCII, garantindo versionamento em texto puro, carregamento instantâneo e zero dependência de arquivos binários externos.
> * **Modelo de Penalização com Tetos (*Caps*):** Na formulação do Índice de Saúde ($IS$), limitei cada componente de penalidade (40 pts para alarmes, 35 pts para rede e 25 pts para desgaste) para evitar que um pico isolado de falsos alarmes zere o indicador de um ativo que mantém boa comunicação e manutenção em dia.
> * **Busca $O(1)$ e Ordenação Composta:** A escolha de indexar os ativos por `id_ativo` via tabelas *hash* (dicionários Python) e ordená-los por chave composta (`indice_saude` ascendente + `criticidade_via` descendente) garante baixa latência na consulta do mapa e priorização imediata de trechos de alto risco.
> * **Stack Planejada para a Sprint 02:** Utilização de **Python**, **Pandas** e **NumPy** para manipulação de dados, **Scikit-Learn** para o modelo de Regressão Linear e **Streamlit + Plotly/Folium** para prototipação rápida e interativa do dashboard operacional.

### 📢 Observações Gerais

* **Participação na Competição (FIAP NEXT):** [] Sim, aceito participar / [x] Não vou participar .
* **Plano para a Sprint 02:** Na próxima etapa, será implementado o gerador de dataset sintético (`data_generator.py`), o motor de diagnóstico e matriz de risco (`cma_engine.py`), o módulo de regressão linear (`predictor.py`) e a interface web interativa (`app.py`).
* **Referências Bibliográficas:**
  * MOTIVA (Grupo CCR). *Apresentação Oficial do Enterprise Challenge 2026.2 — Centro Inteligente de Monitoramento de Ativos Rodoviários (CMA).* 2026.
  * ABNT NBR ISO 55000. *Gestão de ativos — Visão geral, princípios e terminologia.*
  * KARDEC, A.; NASCIF, J. *Manutenção: Função Estratégica.* 5ª ed. Qualitymark, 2019.
  * MCKINNEY, W. *Python para Análise de Dados.* 3ª ed. Novatec, 2023.
  * GÉRON, A. *Mãos à Obra: Aprendizado de Máquina com Scikit-Learn, Keras & TensorFlow.* 2ª ed. Alta Books, 2021.

---

## 🔧 Como executar o código

> **Nota sobre a Sprint 01:** Conforme estabelecido no escopo da primeira entrega, o foco desta etapa é a **pesquisa, modelagem matemática e definição arquitetural**, não havendo código funcional executável nesta fase.


```

---

## 📋 Licença

<img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/cc.svg?ref=chooser-v1"><img style="height:22px!important;margin-left:3px;vertical-align:text-bottom;" src="https://mirrors.creativecommons.org/presskit/icons/by.svg?ref=chooser-v1"><p xmlns:cc="http://creativecommons.org/ns#" xmlns:dct="http://purl.org/dc/terms/"><a property="dct:title" rel="cc:attributionURL" href="https://github.com/fiap-tutoria/FIAP-PORTFOLIO-AI">TEMPLATE - FIAP PORTFÓLIO AI</a> por <a rel="cc:attributionURL dct:creator" property="cc:attributionName" href="https://fiap.com.br">FIAP</a> está licenciado sobre <a href="http://creativecommons.org/licenses/by/4.0/?ref=chooser-v1" target="_blank" rel="license noopener noreferrer" style="display:inline-block;">Attribution 4.0 International</a>.</p>
