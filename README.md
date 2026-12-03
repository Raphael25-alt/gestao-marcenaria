# 🪵 Sistema de Orçamento e Gestão de Produção — Marcenaria Sob Medida

Sistema web desenvolvido para automatizar o cálculo de cubagem de madeira maciça ($m^3$), precificação de móveis rústicos sob medida, envio rápido de propostas via WhatsApp e acompanhamento da linha de produção (Kanban).

🔗 **Acesse o sistema online:** [https://raphael25-alt.github.io/gestao-marcenaria/](https://raphael25-alt.github.io/gestao-marcenaria/)

---

## 🎯 Problema Resolvido
Em marcenarias de móveis rústicos e sob medida, calcular orçamentos manualmente gera erros de conversão de medidas, esquecimento de margem de perda (desperdício no corte/aplainamento) e falta de visibilidade sobre o que está em produção na oficina. Este projeto centraliza todo o fluxo comercial e operacional em uma interface responsiva (Desktop e Mobile).

---

## ⚙️ Funcionalidades Principais

* **Calculadora de Orçamentos em Tempo Real:**
  * Conversão automática de medidas (comprimento em metros, largura e espessura em centímetros) para volume em metros cúbicos ($m^3$).
  * Aplicação de margem percentual de perda/quebra de madeira.
  * Soma de insumos extras por peça (resina epóxi, ferragens, acabamento), mão de obra e margem de lucro líquida.
* **Integração Direta com WhatsApp:**
  * Geração automática de resumo formatado com especificações do projeto, prazo e valor final, abrindo o chat do cliente com um clique.
* **Quadro Kanban de Produção:**
  * Controle visual do ciclo de vida do pedido: `Orçamento` → `Aprovado` → `Corte` → `Acabamento` → `Entregue`.
  * Indicadores financeiros no topo (Orçamentos em Aberto, Em Produção e Faturamento Entregue).
* **Gestão de Clientes, Madeiras e Backup:**
  * Cadastro de clientes e tabela dinâmica de preços por $m^3$ e estoque de espécies (ex.: Cumaru, Piquiá, Angelim Pedra, Itaúba).
  * Persistência local (`localStorage`) com exportação e importação de backup em arquivo `.json`.

---

## 🧮 Regra de Negócio (Cálculo de Cubagem e Preço)

$$\text{Volume Bruto } (m^3) = \text{Comprimento (m)} \times \frac{\text{Largura (cm)}}{100} \times \frac{\text{Espessura (cm)}}{100}$$

$$\text{Volume Final } (m^3) = \text{Volume Bruto} \times \text{Quantidade} \times \left(1 + \frac{\text{Perda (\%)}}{100}\right)$$

$$\text{Valor Total} = \left[\sum (\text{Volume Final} \times \text{Preço } m^3 + \text{Insumos}) + \text{Mão de Obra}\right] \times \left(1 + \frac{\text{Lucro (\%)}}{100}\right)$$

---

## 🛠️ Tecnologias Utilizadas

* **Front-end (Versão Web / GitHub Pages):** HTML5, CSS3 (Design Responsivo) e JavaScript (Vanilla JS + LocalStorage).
* **Arquitetura Back-end & Banco de Dados (Projeto Completo):** Python (FastAPI), SQLAlchemy, Pydantic e MySQL.

---

## 👨‍💻 Autor

**Raphael Teixeira Lacerda**  
Estudante de Engenharia de Software — Manaus, AM  
[![GitHub](https://img.shields.io/badge/GitHub-Raphael25--alt-181717?style=flat&logo=github)](https://github.com/Raphael25-alt)
