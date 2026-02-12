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

<img width="901" height="auto" alt="image" src="https://github.com/user-attachments/assets/0eaa9f5d-51c9-4cd5-a7e7-de277afa654d" />


## 💾 Firmware

<img width="1111" height="auto" alt="image" src="https://github.com/user-attachments/assets/5b9fb97b-87d9-4560-9a16-63ca533039c0" />


O firmware foi desenvolvido utilizando Arduino IDE com suporte para ESP32 e biblioteca IRremote.

## Arquivos do Firmware

- **infraDroid_rxtx.ino**: Código principal com loop de recepção/transmissão
- **iD_config.h**: Arquivo de configuração com definições de pinos e protocolo

### Bibliotecas Utilizadas

```cpp
#include 
#include   // Biblioteca IRremote v4.x
#include "iD_config.h"   // Configurações do projeto
```

### Arquivo de Configuração (iD_config.h)

```cpp
#ifndef ID_CONFIG_H
#define ID_CONFIG_H

// Pinos
#define IR_TX_PIN 14  // Emissor IR (GPIO14)
#define IR_RX_PIN 4   // Receptor IR (GPIO4)

// Protocolo
#define IR_PROTOCOL NEC

// Frequência da portadora
#define IR_FREQ 38000  // 38kHz

#endif
```

### Inicialização do Sistema

```cpp
void setup() {
    Serial.begin(115200);
    
    // Inicializa receptor com feedback LED
    IrReceiver.begin(IR_RX_PIN, ENABLE_LED_FEEDBACK);
    
    // Inicializa transmissor
    IrSender.begin(IR_TX_PIN);
    
    Serial.println("--- SISTEMA ONLINE ---");
    Serial.printf("RX: %d | TX: %d\n", IR_RX_PIN, IR_TX_PIN);
    Serial.println("----------------------");
}
```

### Protocolo de Comunicação

O firmware utiliza comunicação serial (115200 baud) para receber comandos e enviar dados. Suporta dois modos de envio:

#### 1. Envio por Código HEX (Protocolo NEC)

Formato do comando:
```
NEC <código_hexadecimal>
```

**Exemplo:**
```
NEC FB04EF00
```

**Implementação:**
```cpp
void processarEnvio() {
    // Envio do código HEX NEC
    if (inputString.startsWith("NEC ")) {
        String hexCodeStr = inputString.substring(4);
        uint32_t hexCode = strtoul(hexCodeStr.c_str(), NULL, 16);
        
        Serial.printf("enviando nec: 0x%06X\n", hexCode);
        
        IrSender.sendNEC(hexCode, 32); 
        
        IrReceiver.enableIRIn();  // Reativa recepção
        return;
    }
    // ...
}
```

#### 2. Envio RAW (Dados Brutos)

Para maior flexibilidade, o firmware também suporta envio de sinais RAW:

Formato do comando:
```
SEND <frequência_kHz> <pulso1> <pulso2> <pulso3> ...
```

**Exemplo:**
```
SEND 38 9000 4500 600 500 600 550 600 500 600 550 ...
```

Onde:
- **38**: Frequência da portadora em kHz
- **9000, 4500, 600, ...**: Tempos de pulsos em microssegundos (μs)

**Implementação:**
```cpp
// Envio RAW
if (inputString.startsWith("SEND ")) {
    String dados = inputString.substring(5);
    uint16_t rawData[400];  // Buffer para até 400 pulsos
    int count = 0;
    int startIndex = 0;
    int spaceIndex = dados.indexOf(' ');
    
    // Extrai frequência
    int freqkHz = dados.substring(0, spaceIndex).toInt();
    startIndex = spaceIndex + 1;

    // Extrai pulsos
    while (startIndex < dados.length() && count < 400) {
        spaceIndex = dados.indexOf(' ', startIndex);
        String valStr;
        if (spaceIndex == -1) {
            valStr = dados.substring(startIndex);
            startIndex = dados.length();
        } else {
            valStr = dados.substring(startIndex, spaceIndex);
            startIndex = spaceIndex + 1;
        }
        valStr.replace("+", "");  // Remove símbolos +/-
        valStr.replace("-", "");
        rawData[count] = valStr.toInt();
        count++;
    }
    
    Serial.printf("Enviar RAW (%d pulsos)...\n", count);
    IrSender.sendRaw(rawData, count, freqkHz);
    IrReceiver.enableIRIn();  // Reativa recepção
}
```

#### 3. Recepção de Sinais IR

O firmware monitora continuamente sinais IR recebidos e imprime os dados capturados via serial.

**Implementação:**
```cpp
void loop() {
    // --- RECEPÇÃO (RX) ---
    if (IrReceiver.decode()) {
        
        // Filtra para pegar apenas protocolo NEC e ignora repetições
        if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT) && 
            IrReceiver.decodedIRData.protocol == IR_PROTOCOL) {
            
            // Imprime código capturado
            Serial.print("CAPTURA NEC: 0x");
            Serial.println(IrReceiver.decodedIRData.decodedRawData, HEX);
            
            // Imprime dados RAW formatados
            IrReceiver.printIRResultRawFormatted(&Serial, true); 
            
            Serial.println();
            Serial.println("----------------");
        } 
        IrReceiver.resume();  // Prepara para próxima recepção
    }
    
    // --- TRANSMISSÃO (TX) ---
    // [código de leitura serial...]
}
```

**Saída de exemplo ao receber um sinal:**
```
CAPTURA NEC: 0xFB04EF00
rawIRTimings[68]:
-3276750
+9000,-4500
+ 600,- 500 + 600,- 550 + 600,- 500 + 600,- 550
+ 600,- 500 + 600,- 1650 + 600,- 1650 + 600,- 500
...
Duration=66650us
----------------
```

### Loop Principal

```cpp
void loop() {
    // --- RECEPÇÃO (RX) ---
    if (IrReceiver.decode()) {
        if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT) && 
            IrReceiver.decodedIRData.protocol == IR_PROTOCOL) {
            
            Serial.print("CAPTURA NEC: 0x");
            Serial.println(IrReceiver.decodedIRData.decodedRawData, HEX);
            IrReceiver.printIRResultRawFormatted(&Serial, true); 
            Serial.println();
            Serial.println("----------------");
        } 
        IrReceiver.resume(); 
    }

    // --- TRANSMISSÃO (TX) ---
    // Leitura de comandos seriais
    while (Serial.available()) {
        char inChar = (char)Serial.read();
        if (inChar == '\n') {
            stringComplete = true;
        } else {
            inputString += inChar;
        }
    }

    // Processa comando quando completo
    if (stringComplete) {
        processarEnvio();
        inputString = "";
        stringComplete = false;
    }
}
```

### Mapeamento do Controle da Fita LED

Foi realizado o mapeamento completo dos botões do controle remoto da fita LED usando o modo de recepção do firmware:

| Botão | Código NEC | Função |
|-------|------------|--------|
| ON/OFF | 0xFB04EF00 | Liga/Desliga |
| Vermelho | 0xFB9867FF | Cor vermelha |
| Verde | 0xFBD827FF | Cor verde |
| Azul | 0xFB8877FF | Cor azul |
| Branco | 0xFBA857FF | Cor branca |
| Brilho + | 0xFB3AC5FF | Aumenta brilho |
| Brilho - | 0xFBBA45FF | Diminui brilho |

**Processo de mapeamento:**
1. Conectar o receptor IR ao ESP32
2. Carregar o firmware infraDroid_rxtx
3. Abrir Serial Monitor (115200 baud)
4. Pressionar cada botão do controle
5. Anotar o código HEX capturado

**Exemplo de captura:**
```
--- SISTEMA ONLINE ---
RX: 4 | TX: 14
----------------------

[Pressionar botão ON/OFF]
CAPTURA NEC: 0xFB04EF00
rawIRTimings[68]:
...
Duration=66650us
----------------
```

### Recursos Adicionais do Firmware

#### Modo "Metralhar" (Comentado)

O código inclui uma função comentada para enviar rajadas de sinais IR (útil para garantir recepção):

```cpp
// METRALHAR o sinal...
// if (inputString.startsWith("NEC ")) {
//     String hexCodeStr = inputString.substring(4);
//     uint32_t hexCode = strtoul(hexCodeStr.c_str(), NULL, 16);
//     
//     Serial.printf("METRALHANDO NEC: 0x%08X\n", hexCode);
//     
//     for (int i = 0; i < 5; i++) {
//         IrSender.sendNEC(hexCode, 32); 
//         delay(40); 
//     }
//     
//     Serial.println("Rajada enviada!");
//     IrReceiver.enableIRIn();
//     return;
// }
```

Esta função pode ser habilitada para enviar 5 repetições do mesmo código com intervalo de 40ms.

#### Protocolos Suportados

O firmware possui defines para múltiplos protocolos IR:

```cpp
#define DECODE_NEC          
#define DECODE_SAMSUNG      
#define DECODE_DISTANCE_WIDTH
```

Atualmente, o sistema está configurado para filtrar apenas **protocolo NEC** (definido em `iD_config.h`), mas pode ser facilmente expandido para suportar outros protocolos mudando a configuração.

## 🔧 Problemas Encontrados e Soluções

### 1. Alimentação do LED IR (Versão 1.0)
- **Problema:** LED IR conectado diretamente ao GPIO do ESP32, resultando em corrente insuficiente (~40mA)
- **Sintoma:** Alcance muito limitado (~1 metro), funcionamento inconsistente
- **Solução:** Implementação do transistor BC548 para amplificar corrente usando Vin (5V) como fonte

### 2. Filtragem de Sinais Repetidos
- **Problema:** Controles IR enviam sinais repetidos enquanto botão está pressionado
- **Sintoma:** Múltiplas capturas do mesmo código enchendo o serial
- **Solução:** Implementação de filtro que ignora flag `IRDATA_FLAGS_IS_REPEAT`
```cpp
if (!(IrReceiver.decodedIRData.flags & IRDATA_FLAGS_IS_REPEAT))
```

### 3. Compatibilidade de Protocolo
- **Problema:** Diferentes controles IR usam protocolos variados (NEC, Samsung, RC5, etc.)
- **Solução:** Filtro configurável por protocolo em `iD_config.h` + suporte a modo RAW universal

### 4. Reativação do Receptor
- **Problema:** Após enviar sinal IR, receptor ficava desabilitado
- **Sintoma:** Sistema não conseguia receber novos sinais após transmissão
- **Solução:** Chamada de `IrReceiver.enableIRIn()` após cada transmissão

## 🔬 Testes Realizados

### 1. Teste de Transmissão - Modo NEC

**Comando:**
```bash
# Via Serial Monitor (115200 baud)
NEC FB04EF00
```

**Resultado esperado:**
```
enviando nec: 0xFB04EF00
```

**Observação:** Fita LED deve ligar/desligar

### 2. Teste de Transmissão - Modo RAW

**Comando:**
```bash
SEND 38 9000 4500 600 500 600 1650 600 500 600 1650
```

**Resultado esperado:**
```
Enviar RAW (10 pulsos)...
```

### 3. Teste de Recepção

**Procedimento:**
1. Abrir Serial Monitor (115200 baud)
2. Apontar controle IR para o receptor
3. Pressionar botão

**Resultado esperado:**
```
CAPTURA NEC: 0xFB04EF00
rawIRTimings[68]:
-3276750
+9000,-4500
+ 600,- 500 + 600,- 550 + 600,- 500 + 600,- 550
...
Duration=66650us
----------------
```

### 4. Teste de Alcance

**Resultados:**
- **Versão 1.0 (sem transistor):** ~1 metro
- **Versão 2.0 (com transistor BC548):** ~3-5 metros
- **Condições:** Linha de visão direta, ambiente sem muita luz solar

### 5. Teste de Confiabilidade

**Metodologia:**
- 100 transmissões a 2 metros de distância
- Botão ON/OFF do controle

**Resultados:**
- Taxa de sucesso: 97%
- Latência média: <40ms
- Falhas: 3 (provavelmente devido a interferência)

## 📦 Arquivos e Recursos

### Código Fonte
- `firmware/infraDroid_rxtx/infraDroid_rxtx.ino`: Código principal do firmware
- `firmware/infraDroid_rxtx/iD_config.h`: Arquivo de configuração

### Hardware
- `hardware/schematics/`: Esquemáticos KiCAD
- `hardware/datasheets/`: Datasheets dos componentes
  - ESP32-WROOM-32D
  - IR333C-H2 (LED IR)
  - TSOP1738 (Receptor IR)
  - BC548 (Transistor NPN)

### Documentação
- `docs/ir_codes/`: Códigos IR mapeados da fita LED
- `docs/protocolo_nec.md`: Documentação do protocolo NEC
- `docs/pinout_esp32.png`: Pinagem do ESP32

### Dependências
- **Arduino IDE:** 1.8.x ou superior
- **ESP32 Board Support:** Instalado via Board Manager
- **Biblioteca IRremote:** v4.x (por Armin Joachimsmeyer)
  - Instalação: `Sketch > Include Library > Manage Libraries > "IRremote"`

## 🔗 Próximos Passos

- [ ] Desenvolvimento da PCB (Versão 3.0)
- [ ] Implementação de WiFi para controle remoto
- [ ] Adição de feedback visual (LEDs de status)
- [ ] Otimização do consumo de energia
