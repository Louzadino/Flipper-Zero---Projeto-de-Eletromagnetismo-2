# Analisador e Emulador de Ondas Eletromagnéticas (Protótipo Flipper Zero)

   ![Status do Projeto](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)
   ![UFES](https://img.shields.io/badge/Institui%C3%A7%C3%A3o-UFES-blue)
   ![Curso](https://img.shields.io/badge/Curso-Engenharia%20de%20Computa%C3%A7%C3%A3o-orange)

Este repositório contém o desenvolvimento completo de um transceptor híbrido portátil capaz de capturar, analisar e emular ondas eletromagnéticas nas faixas de Radiofrequência (UHF) e Infravermelho. O projeto foi idealizado como requisito prático para a disciplina de **Eletromagnetismo II (2026/01)** na Universidade Federal do Espírito Santo (UFES).

---

## 👥 Integrantes
* Álvaro Antunes
* Felipe Bruno
* Guilherme Louzada Figueiredo

---

## 🎯 Objetivos e Aplicação em Eletromagnetismo II

Diferente de uma abordagem puramente comercial ou de hobbistas (DIY), este projeto foca na validação empírica dos conceitos de campos, ondas e propagação eletromagnética estudados em sala de aula, aplicando diretamente:
* **Capítulo 10 (Propagação):** Análise de atenuação em espaço livre através da Equação de Transmissão de Friis e atenuação por barreiras físicas.
* **Capítulo 11 (Linhas de Transmissão):** Estudo de casamento de impedância entre o circuito transceptor e o elemento irradiante para minimização da Razão de Onda Estacionária (VSWR).
* **Capítulo 13 (Antenas):** Dimensionamento analítico, corte e teste de uma antena monopolo sintonizada manualmente para a frequência de $433.92 \text{ MHz}$.

---

## 🛠️ Especificações do Hardware

O sistema embarcado foi projetado tomando como referência a arquitetura modular de rádio aberto e transcepção compacta, composto por:

### Componentes Principais
* **Microcontrolador Central:** ESP32 DevKit (Processamento de sinais e controle de interface).
* **Transceptor Sub-GHz:** Módulo Texas Instruments CC1101 (Operando na faixa de UHF, configurado para $433.92 \text{ MHz}$).
* **Transdutores Ópticos:** Emissor e Receptor Infravermelho ($940 \text{ nm}$).
* **Interface de Usuário:** Display OLED I2C ($128x64$) e botões de navegação tácteis.
* **Alimentação:** Bateria Li-Po de $3.7\text{V}$ com módulo de carga integrado (TP4056) e conversor Boost DC-DC para regulação em $5\text{V}$.

---

## 📐 Dimensionamento da Antena ($\lambda/4$)

Como requisito fundamental da disciplina, **não são utilizadas antenas comerciais prontas**. O grupo projetou uma antena monopolo de quarto de onda utilizando condutor de cobre rígido. 

O comprimento teórico ($L$) do elemento irradiante foi calculado através da relação entre a velocidade da luz no vácuo ($c \approx 3 \times 10^8 \text{ m/s}$) e a frequência de operação ($f = 433.92 \text{ MHz}$), multiplicado pelo fator de velocidade aproximado do cobre ($k \approx 0.95$):

$$L = \frac{c}{4 \cdot f} \cdot k$$

$$L = \frac{3 \times 10^8}{4 \cdot 433.92 \times 10^6} \cdot 0.95 \approx 0.164 \text{ m} \rightarrow 16.4 \text{ cm}$$

---

## 🔬 Metodologia e Instrumentação de Bancada

Durante a fase de testes e validação, o grupo utiliza a infraestrutura de laboratório da UFES para realizar as seguintes análises no domínio do tempo:
1. **Análise de Portadora:** Visualização no osciloscópio do sinal bruto (RAW) gerado pelo controle original vs. sinal emulado pelo protótipo.
2. **Identificação de Modulação:** Diferenciação visual das técnicas de modulação digital por chaveamento de amplitude (**ASK**) e chaveamento de frequência (**FSK**).

---

## 📅 Cronograma de Desenvolvimento

| Período | Atividades Principais |
| :--- | :--- |
| **Abril** | Estudo de protocolos (IR/RF), levantamento de patentes, aquisição de componentes e testes iniciais de bancada. |
| **Maio** | Programação de firmware da interface (Display/Menu) e dimensionamento/construção da antena monopolo. |
| **Junho** | Integração final de hardware, testes de alcance físico do sinal e modelagem/impressão 3D do case protetivo. |
| **Julho** | Análise de dados experimentais, redação do relatório final e defesa do projeto perante a banca examinadora. |

---

## 🗂️ Estrutura do Repositório

```text
├── firmware/         # Código-fonte desenvolvido para o ESP32 (.ino / PlatformIO)
├── hardware/         # Diagramas esquemáticos e conexões elétricas (Fritzing/KiCad)
├── mecanica/         # Modelos e arquivos STL para impressão 3D do gabinete
├── documentacao/     # Pré-projeto, relatórios de bancada e apresentação final
└── calculos/         # Memória de cálculo das antenas e links de propagação