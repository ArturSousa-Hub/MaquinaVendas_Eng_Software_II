# Sistema de Simulação: Máquina de Vendas Automática (Vending Machine)

Este projeto foi desenvolvido como parte da disciplina de **Engenharia de Software II** no **IFPA - Campus Tucuruí**. O foco aqui é demonstrar como transformar um sistema de hardware/software acoplado em uma solução modular, flexível e preparada para manutenção.

## O Projeto
O sistema simula o funcionamento de uma máquina de venda de produtos (como refrigerantes ou snacks). Ele gerencia desde a consulta de preços e estoque até a validação de pagamentos e a liberação física do item.

---

## Construção e Arquitetura

O código foi construído em duas etapas para evidenciar a importância da boa arquitetura:

### 1. Abordagem Monolítica
No início, tínhamos uma única classe que tentava fazer tudo:
* Controlava motores de liberação.
* Calculava troco.
* Consultava o banco de dados de produtos.
**Resultado:** Um código "espaguete" onde qualquer erro no motor de liberação travava o sistema financeiro da máquina.

### 2. Abordagem Modularizada (Aplicada)
Refatoramos o sistema em módulos independentes, utilizando **Injeção de Dependência**:

* **Domínio (`Produto`):** Uma classe simples que representa o que está sendo vendido.
* **Serviço de Estoque (`EstoqueService`):** Responsável apenas por saber o que tem na máquina e dar baixa após a venda.
* **Serviço Financeiro (`PagamentoService`):** O "cérebro" matemático que valida o dinheiro e calcula o troco.
* **Serviço de Hardware (`DispensadorService`):** Isola os comandos que, em um cenário real, acionariam os motores físicos.
* **Core do Sistema (`MaquinaVendasService`):** A camada de orquestração que une todos os módulos sem se preocupar com os detalhes internos de cada um.

---

## Conceitos de Engenharia Aplicados

Para que este código não fosse apenas um script funcional, mas um software de qualidade, aplicamos:

1.  **SoC (Separation of Concerns):** Cada classe cuida apenas de um "problema". O financeiro não sabe o que é um motor, e o motor não sabe o que é dinheiro.
2.  **Princípio da Responsabilidade Única (SRP):** Evitamos classes "Deus" que fazem tudo.
3.  **Encapsulamento:** Os detalhes de como o troco é calculado ou como o estoque é consultado estão escondidos. O sistema principal apenas chama os métodos necessários.

---

## Reutilização de Código

A maior prova de que o código é bom é a sua capacidade de ser reutilizado em contextos diferentes:
* **`PagamentoService`:** Este módulo pode ser retirado daqui e colocado em um sistema de caixa de supermercado ou estacionamento. A lógica de "valor inserido vs. preço" é universal.
* **`EstoqueService`:** Pode ser reaproveitado em qualquer sistema de inventário simples.

---

## 📊 Síntese de Componentes

| Módulo | Responsabilidade | Reutilizável? |
| :--- | :--- | :--- |
| **Estoque** | Gestão de itens e preços. | Sim (Gestão de Estoque) |
| **Financeiro** | Validação de valores e troco. | Sim (Sistemas de PDV) |
| **Hardware** | Interface com motores de saída. | Sim (Automação Industrial) |
| **Service** | Orquestração da compra. | Não (Específico da Máquina) |

---
**Autor:** Artur Sousa
**Disciplina:** Engenharia de Software II
