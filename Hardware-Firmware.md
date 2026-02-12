# Hardware e Firmware

Esta página documenta o desenvolvimento do hardware e firmware do projeto infraDroid, incluindo o circuito eletrônico, esquemático e o código embarcado no ESP32.

## 📟 Visão Geral do Hardware

O hardware do infraDroid é baseado em um microcontrolador **ESP32-WROOM-32D** que controla um emissor e receptor infravermelho. O sistema permite tanto a transmissão quanto a recepção de sinais IR para controlar dispositivos como fitas de LED RGB.

### Componentes Principais

- **ESP32-WROOM-32D**: Microcontrolador principal com WiFi/Bluetooth
- **LED IR Emissor (IR333C-H2)**: Diodo emissor infravermelho de alta potência
- **Receptor IR (TSOP1738)**: Sensor receptor infravermelho 38kHz
- **Transistor BC548**: Amplificador para o LED emissor
- **Resistor 220Ω**: Limitador de corrente para o LED IR
- **Resistor 10kΩ**: Pull-down para o transistor

## 🔌 Evolução do Hardware

<img width="1286" height="auto" alt="image" src="https://github.com/user-attachments/assets/e6feaf8c-8f75-4ac6-a2a3-3666e4fc76e1" />


### Versão 1.0
A primeira versão utilizava conexão direta do LED IR ao pino GPIO do ESP32, resultando em:
- **Problemas:**
  - Alimentação insuficiente via pino GPIO (máx. 40mA)
  - Alcance limitado do sinal IR
  - Funcionamento inconsistente

### Versão 2.0 (Atual)
Implementação melhorada com transistor BC548:
- **Melhorias:**
  - Alimentação do LED IR através do pino Vin (5V)
  - Transistor BC548 implementado para amplificação
  - Maior alcance e confiabilidade do sinal
  - Otimização do circuito na protoboard

### Versão 3.0 (Planejada)
- PCB personalizada
- Case protetor
- Conectores padronizados
- Melhorias na robustez mecânica

## 📐 Esquemático do Circuito

O circuito foi desenvolvido no KiCAD e possui três módulos principais:

### Módulo Emissor (EMITTER)

```
+5V ────┬──── R1 (220Ω) ──── D1 (IR333C-H2) ──┐
        │                                      │
        │                                    ┌─┴─┐
        │                              IO14 ─┤ C │── BC548 (Q1)
        │                                    ├─┬─┤
        │                                    │ E │
        └──── R2 (10kΩ) ───────────────────┬┘ └┘
                                           │
                                          GND
```

**Conexões:**
- **IO14 (ESP32)** → Base do transistor BC548 (via R2)
- **Coletor (BC548)** → Cátodo do LED IR (D1)
- **Emissor (BC548)** → GND
- **Ânodo (LED IR)** → +5V (via R1)

### Módulo Receptor (RECEIVER)

```
+3.3V ──── TSOP1738 ──── IO4 (ESP32)
             │
            GND
```

**Conexões:**
- **Vcc (TSOP1738)** → +3.3V
- **OUT (TSOP1738)** → IO4 (ESP32)
- **GND (TSOP1738)** → GND

### Pinagem Completa

| Componente | Pino ESP32 | Função |
|------------|------------|--------|
| LED IR (via transistor) | IO14 | Transmissão IR |
| Receptor IR | IO4 | Recepção IR |
| Base Transistor | IO14 | Controle PWM |

## 💾 Firmware

O firmware foi desenvolvido utilizando Arduino IDE com suporte para ESP32 e biblioteca IRremote.

### Bibliotecas Utilizadas

```cpp
#include 
#include 
#include 
#include 
#include 
```

### Configuração dos Pinos

```cpp
// Definições de hardware
const uint16_t kIrEmitterPin = 14;  // GPIO14 para emissor
const uint16_t kIrReceiverPin = 4;  // GPIO4 para receptor

// Objetos IR
IRsend irsend(kIrEmitterPin);
IRrecv irrecv(kIrReceiverPin);
decode_results results;
```

### Protocolo de Comunicação

O firmware utiliza comunicação serial (115200 baud) para receber comandos e enviar dados:

#### Comandos de Transmissão

O formato de comando para envio de sinais IR via serial é:

```
SEND <frequência> <marca> <espaço> <pulsos...>
```

**Exemplo:**
```
SEND 38 9000 4500 600 500 600 550 600 500 600 550 600 500...
```

Onde:
- **38**: Frequência da portadora em kHz
- **9000**: Tempo de marca inicial (AGC burst) em μs
- **4500**: Tempo de espaço inicial em μs
- **Sequência de pulsos**: Alternância de marcas e espaços em μs

#### Recepção de Sinais

Quando um sinal IR é detectado, o firmware retorna:

```
CAPTURA NEC: 0xFB04EF00
rawIRTimings[68]:
-3276750
+9000,-4500
+ 600,- 500 + 600,- 550 + 600,- 500 + 600,- 550
...
Duration=66650us
```

### Mapeamento do Controle da Fita LED

Foi realizado o mapeamento completo dos botões do controle remoto da fita LED:

| Botão | Código NEC | Função |
|-------|------------|--------|
| ON/OFF | 0xFB04EF00 | Liga/Desliga |
| Vermelho | 0xFB9867FF | Cor vermelha |
| Verde | 0xFBD827FF | Cor verde |
| Azul | 0xFB8877FF | Cor azul |
| Branco | 0xFBA857FF | Cor branca |
| Brilho + | 0xFB3AC5FF | Aumenta brilho |
| Brilho - | 0xFBBA45FF | Diminui brilho |
| ... | ... | ... |

### Implementação do Protocolo NEC

O protocolo NEC foi escolhido por ser amplamente utilizado em controles remotos IR:

```cpp
void sendNECCommand(uint32_t data) {
  irsend.sendNEC(data, 32);
}

void receiveIRSignal() {
  if (irrecv.decode(&results)) {
    if (results.decode_type == NEC) {
      Serial.print("CAPTURA NEC: 0x");
      Serial.println(results.value, HEX);
      
      // Imprime dados RAW
      Serial.print("rawIRTimings[");
      Serial.print(results.rawlen);
      Serial.println("]:");
      
      for (uint16_t i = 1; i < results.rawlen; i++) {
        if (i % 2 == 0) Serial.print("+");
        else Serial.print("-");
        Serial.print(results.rawbuf[i] * kRawTick, DEC);
        if (i < results.rawlen - 1) Serial.print(" ");
      }
      Serial.println();
    }
    irrecv.resume();
  }
}
```

### Tratamento de Dados RAW

Para maior flexibilidade, o firmware também suporta envio de dados RAW:

```cpp
void sendRawCommand(String command) {
  // Parse do comando SEND
  int frequency = parseFrequency(command);
  uint16_t rawData[MAX_IR_DATA_SIZE];
  uint16_t rawDataLen = parseRawData(command, rawData);
  
  // Configura frequência da portadora
  irsend.enableIROut(frequency);
  
  // Envia dados RAW
  irsend.sendRaw(rawData, rawDataLen, frequency);
}
```

## 🔧 Problemas Encontrados e Soluções

### 1. Protocolo NEC
- **Problema:** Dificuldade em decodificar sinais NEC corretamente
- **Solução:** Implementação de parser de dados RAW como alternativa

### 2. Integração com Hardware
- **Problema:** Alimentação insuficiente do LED IR
- **Solução:** Implementação do transistor BC548 para amplificação

### 3. Emissão de Dados RAW
- **Problema:** Timings imprecisos nos pulsos IR
- **Solução:** Uso da biblioteca IRremote com ajustes de calibração

## 🔬 Testes Realizados

1. **Teste de Alcance:** 
   - Versão 1.0: ~1 metro
   - Versão 2.0: ~3-5 metros

2. **Teste de Compatibilidade:**
   - ✅ Controle de fita LED RGB
   - ✅ Recepção de múltiplos protocolos IR
   - ✅ Transmissão de comandos customizados

3. **Teste de Confiabilidade:**
   - Taxa de sucesso: >95% em distância de 2m
   - Latência: <50ms

## 📦 Arquivos e Recursos

- `firmware/infradroid_esp32/`: Código fonte do firmware
- `hardware/schematics/`: Esquemáticos KiCAD
- `hardware/datasheets/`: Datasheets dos componentes
- `docs/ir_codes/`: Códigos IR mapeados

## 🔗 Próximos Passos

- [ ] Desenvolvimento da PCB (Versão 3.0)
- [ ] Implementação de WiFi para controle remoto
- [ ] Adição de feedback visual (LEDs de status)
- [ ] Otimização do consumo de energia