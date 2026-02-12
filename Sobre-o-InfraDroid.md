<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/d0ab7f8b-28af-40a1-9eb5-d445c337b847" />

## Bem-vindo ao infraDroid

O **infraDroid** é um projeto desenvolvido pela equipe DevTitans em parceria com UFAM, ICOMP e Motorola, que visa integrar controle infravermelho ao Android Open Source Project (AOSP).

## 📋 Sobre o Projeto

O infraDroid permite controlar dispositivos IR (como fitas de LED) através de um aplicativo Android, utilizando um emissor/receptor infravermelho baseado em ESP32. O projeto implementa uma integração completa desde o hardware até a aplicação Android, passando por todas as camadas do sistema AOSP.

### Objetivo Principal

Integrar um emissor IR baseado em ESP32 ao AOSP para controle de dispositivos em um app Android, implementando driver de kernel e HAL ConsumerIr, permitindo envio de sinais IR via API padrão do Android.

### Objetivos Específicos

- Desenvolver e integrar driver de kernel para o emissor IR no ESP32
- Implementar HAL ConsumerIr compatível com a API Android
- Criar aplicativo de controle que envie sinais IR usando a API padrão
- **Desafio Extra:** Implementar no aplicativo a recepção de dados via infravermelho

## 🏗️ Arquitetura do Sistema

O projeto é composto por quatro camadas principais:

<img width="1012" height="auto" alt="image" src="https://github.com/user-attachments/assets/845b183d-e14c-4654-88c1-0c8365925106" />


```
┌─────────────────┐
│   Aplicativo    │  Android App (Interface de usuário)
├─────────────────┤
│      HAL        │  ConsumerIr HAL (Abstração de hardware)
├─────────────────┤
│  Driver Linux   │  Kernel Module (Comunicação com ESP32)
├─────────────────┤
│  Hardware/FW    │  ESP32 + IR Emitter/Receiver
└─────────────────┘
         ↓
    Fita LED / Dispositivos IR
```

## 👥 Equipe

**Equipe 5 - DevTitans:**

<img src="https://github.com/user-attachments/assets/95c9c2e9-05d6-4d6b-8d55-3ca7872832fb" style="width:500px; height:auto;">



- **Roger Mateus França da Silva** - Engenheiro de HAL
- **Maicon Dequicy de Souza Costa** - Engenheiro de Aplicação e Integração
- **Davi Gabriel Ribeiro Castro** - Engenheiro de Framework e Pesquisa
- **Ayrton Denner Marinho de Araújo** - Engenheiro de Hardware e Firmware
- **Carlos Gabriel Raposo Melo** - Engenheiro de Kernel

## 📚 Navegação da Wiki

- **[Hardware e Firmware](Hardware-Firmware)** - Detalhes sobre o circuito, esquemático e firmware do ESP32
- **[Driver Linux](Driver-Linux)** - Implementação do driver de kernel e comunicação serial
- **[HAL ConsumerIr](HAL-ConsumerIr)** - Integração da HAL nativa do Android
- **[Aplicativo Android](Aplicativo-Android)** - Interface de usuário e integração com a HAL
- **[Testes e Integração](Testes-Integracao)** - Procedimentos de teste e validação

## 🚀 Status do Projeto

O projeto está em desenvolvimento ativo. Consulte o [Cronograma](Cronograma) para detalhes sobre as atividades concluídas e próximos passos.

### Marcos Importantes

- ✅ Montagem do hardware (Versão 1.0 e 2.0)
- ✅ Firmware emissor/receptor desenvolvido
- ✅ Driver Linux criado
- ✅ HAL ConsumerIr integrada ao kernel
- 🔄 Testes da HAL no emulador AOSP (em progresso)
- 🔄 Aplicativo Android (layout concluído, integração em progresso)
- ⏳ Port para Motorola G100 (planejado)

## 📖 Recursos Adicionais

- [Repositório GitHub](https://github.com/seu-usuario/infradroid)
- [HAL ConsumerIr Nativa do Android](https://cs.android.com/android/platform/superproject/main/+/main:hardware/interfaces/ir/aidl/)
- [Documentação ESP32](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/)
- [AOSP Documentation](https://source.android.com/)

## 🤝 Contribuindo

Este é um projeto acadêmico desenvolvido como parte do curso na UFAM. Para dúvidas ou sugestões, entre em contato com a equipe.