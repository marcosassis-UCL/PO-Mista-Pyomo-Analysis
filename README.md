# ☀️ Otimização Logística e Operacional: Fortlev Solar

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Pyomo](https://img.shields.io/badge/Library-Pyomo-orange.svg)](http://www.pyomo.org/)
[![Solver](https://img.shields.io/badge/Solver-GLPK-green.svg)](https://www.gnu.org/software/glpk/)

Este repositório contém o desenvolvimento de um modelo de **Programação Inteira Mista (MIP)** aplicado a um estudo de caso da **Fortlev Solar**. O projeto integra análise de mercado, modelagem matemática e resolução computacional para otimizar custos operacionais.

---

## 📋 Escopo do Projeto

O trabalho foi estruturado em quatro etapas fundamentais:
1.  **Análise de Mercado:** Identificação de requisitos e desafios em vagas reais na área de Dados e Otimização.
2.  **Estudo de Caso:** Definição de um problema de negócio real (Fortlev Solar) com características de Programação Linear Mista.
3.  **Modelagem Matemática:** Formulação do problema com variáveis binárias, contínuas e restrições operacionais.
4.  **Implementação:** Codificação em **Python** utilizando a biblioteca **Pyomo** e o solver **GLPK**.

## 🧠 O Problema de Otimização

O objetivo central é **minimizar o custo total** da operação, equilibrando investimentos fixos estratégicos e custos variáveis de produção e logística.

### Variáveis de Decisão
O modelo utiliza 8 variáveis, incluindo:
* **Decisões Binárias ($x_1$ a $x_4$):** Decisões de "Sim/Não" sobre abertura de filiais, conformidade com a NBR 16690, contratação de transportadoras e logística reversa.
* **Decisões Contínuas ($x_5$ a $x_8$):** Definição de volume de módulos, verba de contingência, horas de engenharia e orçamento de frete.

### Restrições Principais
O modelo respeita regras rígidas de negócio, como:
* **Orçamento Fixo:** Limite de R$ 60.000,00 para investimentos em infraestrutura.
* **Capacidade Operacional:** O volume de módulos é condicionado à existência de logística reversa.
* **Segurança:** Ajuste automático de contingência financeira caso transportadoras externas não sejam utilizadas.
* **Demanda Técnica:** Horas de engenharia vinculadas ao volume de produção e normas técnicas.

## 🛠️ Tecnologias Utilizadas

* **Python 3**: Linguagem de programação.
* **Pyomo**: Framework para modelagem de problemas de otimização.
* **GLPK (GNU Linear Programming Kit)**: Motor de cálculo (solver) para encontrar a solução ótima.
* **Google Colab**: Ambiente de desenvolvimento e execução.

## 🚀 Como Executar

1.  Abra o arquivo `.ipynb` no **Google Colab**.
2.  Certifique-se de que o comando de instalação do solver (`!apt-get install -y -qq glpk-utils`) está no topo do notebook.
3.  Execute todas as células para visualizar o status da resolução e o detalhamento financeiro da operação otimizada.

---
**Desenvolvido por:** Marcos Vinicius de Assis & [Nome da Dupla]
**Disciplina:** Pesquisa Operacional
**Instituição:** Faculdade UCL
