# 🔐 Sistema de Controle de Acesso RFID com ESP32

\<p align="center">   \<img src="[https://img.shields.io/badge/ESP32-IoT-blue?style=for-the-badge&logo=espressif](https://img.shields.io/badge/ESP32-IoT-blue?style=for-the-badge\&logo=espressif)" />   \<img src="[https://img.shields.io/badge/C%2B%2B-Arduino-orange?style=for-the-badge&logo=cplusplus](https://img.shields.io/badge/C%2B%2B-Arduino-orange?style=for-the-badge\&logo=cplusplus)" />   \<img src="[https://img.shields.io/badge/Simulação-Wokwi-green?style=for-the-badge](https://img.shields.io/badge/Simulação-Wokwi-green?style=for-the-badge)" /> \</p>

## 📌 Sobre o projeto

Este projeto consiste no desenvolvimento de um sistema de controle de acesso utilizando tecnologia RFID (Radio Frequency Identification), integrado a um microcontrolador ESP32.

A proposta é identificar cartões por meio de seus códigos UID, verificar se estão cadastrados como autorizados e controlar a liberação ou negação do acesso através de um LED.

O projeto foi desenvolvido e testado no simulador **Wokwi**, permitindo reproduzir o funcionamento de um sistema embarcado sem a necessidade de componentes físicos.

## ⚙️ Funcionalidades

- 📡 Leitura de cartões por meio do módulo RFID RC522.
- 🔎 Identificação dos cartões através do código UID.
- 🔐 Verificação de cartões autorizados.
- 🟢 Liberação de acesso com LED aceso por 2 segundos.
- 🔴 Negação de acesso com 3 piscadas do LED.
- ⏱️ Controle de intervalo entre as leituras.
- 🛠️ Possibilidade de cadastrar novos cartões autorizados.

## 🧰 Tecnologias e componentes

| Componente     | Utilização                   |
| -------------- | ---------------------------- |
| ESP32          | Microcontrolador principal   |
| RFID RC522     | Leitura dos cartões          |
| LED            | Indicação visual do acesso   |
| Resistor 220 Ω | Limitação de corrente do LED |
| C++            | Desenvolvimento da lógica    |
| Wokwi          | Simulação do circuito        |

## 🔌 Ligações do circuito

| ESP32 | Componente   |
| ----- | ------------ |
| 3V3   | RC522 - 3.3V |
| GND   | RC522 - GND  |
| D5    | RC522 - SDA  |
| D18   | RC522 - SCK  |
| D23   | RC522 - MOSI |
| D19   | RC522 - MISO |
| D21   | RC522 - RST  |
| D2    | LED - Anodo  |

O catodo do LED é conectado ao resistor de 220 Ω, que posteriormente é ligado ao GND.

## 💻 Cartões cadastrados

O sistema utiliza uma lista de códigos UID para identificar os cartões autorizados.

| Cartão   | UID        | Resultado       |
| -------- | ---------- | --------------- |
| Azul     | `01020304` | Acesso liberado |
| Verde    | `11223344` | Acesso liberado |
| Vermelho | `AABBCCDD` | Acesso liberado |

Os demais cartões utilizados na simulação não cadastrados na lista recebem acesso negado.

## 🧠 Funcionamento do sistema

1. O leitor RFID RC522 identifica a aproximação de um cartão.
2. O módulo realiza a leitura do código UID.
3. O ESP32 recebe e processa essa informação.
4. O código é comparado com a lista de cartões autorizados.
5. O sistema determina se o acesso será liberado ou negado.
6. O LED apresenta o resultado da verificação.

## 🖥️ Simulação

O projeto foi desenvolvido no Wokwi, utilizando um ESP32, um leitor RFID RC522 e um LED.

🔗 **Acesse o projeto:** [Sistema RFID no Wokwi](https://wokwi.com/projects/482864957772905473)

## 📷 Demonstração

As imagens abaixo podem ser adicionadas à pasta `images` do repositório:

- `circuito.png` – Montagem completa do circuito.
- `codigo.png` – Cadastro dos cartões autorizados.
- `teste-rfid.png` – Teste do cartão vermelho com acesso liberado.

## 🎯 Objetivo de aprendizagem

Este projeto faz parte da minha jornada de aprendizado em tecnologia, com foco no desenvolvimento de sistemas, Internet das Coisas (IoT) e sistemas embarcados.

Durante o desenvolvimento, pude praticar conceitos de programação em C++, comunicação entre dispositivos, identificação RFID, controle de componentes eletrônicos e lógica de decisão utilizando o ESP32.

## 🚀 Próximos passos

- Implementar comunicação Wi-Fi com o ESP32.
- Integrar o sistema a um banco de dados.
- Criar um painel web para gerenciamento de usuários e cartões.
- Desenvolver um histórico de acessos.
- Explorar novas aplicações de IoT e automação.

---

**Desenvolvido por Reici Pandini**

Estudante de Desenvolvimento de Sistemas | Interessado em IoT, Sistemas Embarcados, Automação e Desenvolvimento de Software.

[GitHub](https://github.com/reicipandini)
