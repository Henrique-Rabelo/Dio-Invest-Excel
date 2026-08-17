# 📊 Simulador de Carteira e Projeção de Investimentos em FIIs

Este repositório contém a documentação e a ferramenta prática desenvolvida para o **Desafio de Projeto da DIO**, aplicando conceitos de Excel e engenharia financeira pessoal no contexto de Fundos Imobiliários (FIIs) e alocação estratégica por perfil de investidor.

A simulação é baseada na estrutura e lógica propostas no modelo de premissas financeiras.

---

## 🎯 Objetivos do Projeto

* **Simulação de Acúmulo de Patrimônio:** Utilizar fórmulas de valor futuro (`VF` ou `FV`) para projetar o crescimento de aportes mensais com base em uma taxa de juros compostos.
* **Projeção de Renda Passiva (Dividendos):** Estimar o rendimento mensal gerado a partir do patrimônio acumulado em diferentes horizontes temporais (2, 5, 10, 20 e 30 anos).
* **Alocação Inteligente por Perfil:** Automatizar a recomendação de tipos de FII (Papel, Tijolo, Híbridos, FOFs, Desenvolvimento, Hotelaria) cruzando o perfil do investidor com chaves dinâmicas e fórmulas de busca.

---

## 🛠️ Estrutura e Lógica da Planilha (`Modelo DIO Invest.xlsx`)

A planilha está dividida em duas abas funcionais:

### 1. Aba Principal (`APP`)
Esta aba centraliza as entradas do usuário, o simulador de cenários e o painel de distribuição por tipo de ativo:

* **Configurações Iniciais:**
  * **Salário de Referência:** R$ 2.000,00 (base para sugestão de investimento).
  * **Sugestão de Aporte (30%):** Calculado dinamicamente com `=D12*30%` (R$ 600,00).
  * **Rendimento da Carteira:** Base estimada de 0,6% ao mês.
* **Investimento Mensal Personalizado:**
  * Configuração de quanto o usuário escolhe investir, quantidade de anos e a taxa de rendimento esperada.
  * **Fórmula do Patrimônio Acumulado:**
    ```excel
    =VF(Taxa_Mensal; Anos * 12; -Aporte_Mensal)
    ```
  * **Fórmula de Dividendos Mensais Estimados:**
    ```excel
    =Patrimonio_Acumulado * Rendimento_Carteira
    ```
* **Cenários Comparativos:**
  Tabela projetando o patrimônio e os dividendos gerados para os prazos de **2, 5, 10, 20 e 30 anos** usando referências absolutas e a fórmula de valor futuro.
* **Sugestão de Distribuição (Asset Allocation):**
  Ajusta a compra mensal de FIIs de acordo com o Perfil selecionado (Conservador, Moderado ou Agressivo) utilizando `PROCV` (`VLOOKUP`):
  ```excel
  =PROCV(Perfil & "-" & Tipo_FII; Planilha2!$A:$D; 4; FALSO)
  ```

### 2. Aba Base de Dados (`Planilha2`)
Contém o mapeamento de porcentagens recomendadas para cada perfil de risco:
* **Chave Unificada:** Criação de um indexador combinando perfil e tipo (Ex: `Moderado-PAPEL`, `Conservador-TIJOLO`) usando concatenação (`=B3&"-"&C3`).
* **Matriz de Pesquisa:** Facilita as consultas do painel principal para que a alteração de perfil na aba `APP` atualize toda a planilha instantaneamente.

---

## 📁 Arquivos no Repositório

* **`Modelo DIO Invest.xlsx`:** A planilha base com a estrutura visual e fórmulas implementadas para estudo e simulação.
* **`README.md`:** Este documento de descrição e resumo técnico do projeto.

---

*Desafio desenvolvido por Henriquerabelo na jornada de aprendizado da DIO.*
