# 🖥️ Monitor IoT de Temperatura de Servidor

## 📋 Descrição do Projeto

Sistema de monitoramento remoto de temperatura de um servidor usando IoT com ESP32.
O dispositivo lê a temperatura continuamente e envia os dados via MQTT para a nuvem,
permitindo monitorar o servidor de qualquer lugar do mundo.

---

## 🔩 Componentes

| Componente         | Quantidade | Função                              |
|--------------------|-----------|--------------------------------------|
| ESP32 DevKit V1    | 1         | Microcontrolador com WiFi integrado  |
| DHT22              | 1         | Sensor de temperatura e umidade      |
| Display OLED 128x64| 1         | Exibição local dos dados (I2C)       |
| LED Verde          | 1         | Indica temperatura NORMAL            |
| LED Amarelo        | 1         | Indica temperatura em AVISO          |
| LED Vermelho       | 1         | Indica temperatura CRÍTICA           |
| Resistor 220Ω      | 3         | Proteção dos LEDs                    |

---

## 🔌 Diagrama de Ligações

```
ESP32           DHT22
D4    ────────  DATA
3V3   ────────  VCC
GND   ────────  GND

ESP32           OLED SSD1306
D21   ────────  SDA
D22   ────────  SCL
3V3   ────────  VCC
GND   ────────  GND

ESP32           LEDs (com resistor 220Ω em série)
D5    ── 220Ω ── LED VERDE (Normal)
D18   ── 220Ω ── LED AMARELO (Aviso)
D2    ── 220Ω ── LED VERMELHO (Crítico)
```

---

## 📡 Protocolo MQTT

**Broker:** `broker.hivemq.com` (gratuito, sem cadastro)
**Porta:** `1883`

### Tópicos publicados pelo ESP32:

| Tópico                              | Dados publicados         | Exemplo        |
|-------------------------------------|--------------------------|----------------|
| `escola/iot/servidor/temperatura`   | Temperatura em °C        | `45.30`        |
| `escola/iot/servidor/umidade`       | Umidade relativa em %    | `38.20`        |
| `escola/iot/servidor/status`        | Estado atual             | `NORMAL`       |
| `escola/iot/servidor/alerta`        | JSON com detalhes        | `{"nivel":"OK","temp":45.3}` |

### Tópico que o ESP32 escuta (comandos remotos):

| Tópico                              | Mensagem   | Ação          |
|-------------------------------------|------------|---------------|
| `escola/iot/servidor/comando`       | `reset`    | Reinicia ESP32|

---

## 🌡️ Faixas de Temperatura

| Faixa           | LED        | Status    | Ação                        |
|-----------------|-----------|-----------|------------------------------|
| < 60°C          | 🟢 Verde  | NORMAL    | Monitoramento contínuo       |
| 60°C – 74.9°C   | 🟡 Amarelo| AVISO     | Alerta publicado no MQTT     |
| ≥ 75°C          | 🔴 Vermelho| CRITICO   | Alerta crítico no MQTT       |

---

## 🚀 Como Usar no Wokwi

1. Acesse [wokwi.com](https://wokwi.com) e clique em **New Project → ESP32**
2. Substitua o conteúdo de `sketch.ino` pelo código deste projeto
3. Substitua o conteúdo de `diagram.json` pelo arquivo deste projeto
4. Clique em **Libraries** e adicione as bibliotecas do `libraries.txt`
5. Clique em ▶️ **Run** para iniciar a simulação

---

## 📊 Como Ver os Dados em Tempo Real

### Opção 1 – Dashboard WebSocket do HiveMQ (recomendado)
1. Acesse: https://www.hivemq.com/demos/websocket-client/
2. Clique em **Connect** (configuração padrão já aponta para broker.hivemq.com)
3. Em **Subscriptions**, clique em **Add New Topic Subscription**
4. Digite: `escola/iot/servidor/#`  (o # captura todos os sub-tópicos)
5. Clique em **Subscribe**
6. Inicie a simulação no Wokwi — os dados aparecem em tempo real!

### Opção 2 – MQTT Explorer (app desktop)
1. Baixe o MQTT Explorer em http://mqtt-explorer.com/
2. Conecte em `broker.hivemq.com:1883`
3. Assine o tópico `escola/iot/servidor/#`

---

## 🏗️ Arquitetura do Sistema

```
┌─────────────────────────────────────────────────────────┐
│                    SERVIDOR FÍSICO                       │
│   [CPU/GPU] ──→ [DHT22] ──→ [ESP32] ──WiFi──→ Internet  │
└─────────────────────────────────────────────────────────┘
                                │
                         [Broker MQTT]
                    broker.hivemq.com:1883
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
       [Celular]           [Computador]       [Dashboard]
    App MQTT Dash        MQTT Explorer      HiveMQ WebSocket
```

---

## 📚 Tecnologias e Conceitos de IoT Abordados

- **Sensor de ambiente** (DHT22 — temperatura e umidade)
- **Microcontrolador com conectividade WiFi** (ESP32)
- **Protocolo MQTT** (publish/subscribe para IoT)
- **Broker na nuvem** (HiveMQ público)
- **Last Will and Testament (LWT)** — detecta quando dispositivo cai
- **Retained Messages** — mantém último status disponível
- **QoS** — qualidade de serviço na entrega de mensagens
- **Display local** (OLED SSD1306 via I2C)
- **Alertas em múltiplos níveis** (Normal / Aviso / Crítico)

---

## ⚙️ Simulação no Wokwi — Testando Alertas

Para simular temperaturas altas e testar os alertas:

1. Clique no componente **DHT22** na simulação
2. Altere o valor de temperatura:
   - `45` → LED Verde (Normal)
   - `65` → LED Amarelo (Aviso)
   - `80` → LED Vermelho (Crítico)
3. Observe o display, os LEDs E os dados chegando no painel MQTT!

---

*Projeto desenvolvido para fins educacionais — Disciplina de IoT*
