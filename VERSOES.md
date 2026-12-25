# Versões do Bancada

O app instalado se atualiza sozinho. Os arquivos abaixo servem para instalar em um aparelho novo ou voltar a uma versão antiga.

## 2.15.0 (25/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/83747d665b887df6fdf50b6a0ace56bead1b5f0a/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/83747d665b887df6fdf50b6a0ace56bead1b5f0a/Bancada.apk)

- Registradores da placa de verdade pelo cabo USB, no Windows: na aba Registradores, escolha "Placa no USB", ou abra "Registradores" na tela Código.
- ESP32-S3, pelo conector USB: pausar, passo por linha ou por instrução, dois pontos de parada, chamadas, processador dos dois núcleos, periféricos, memória e variáveis, para ver e mudar.
- ESP32 DevKit V1: periféricos, memória e variáveis ao vivo, com o programa rodando.
- O app não escreve nos fusíveis do chip nem no controle da memória do programa.
- Baixar uma placa ESP32 traz só os arquivos do chip dela. Antes vinha mais de 1 GB de outros chips.
- Pede o programa novo do Windows (parte nativa 7). Ainda não foi testado em uma placa de verdade.

## 2.14.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/633d0ff1f4fa374b0ef606ecc04ff7828315261d/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/633d0ff1f4fa374b0ef606ecc04ff7828315261d/Bancada.apk)

- Kit 8086: nova placa com 8255, 8253, 8259 e 8250, tela de texto e teclado. O assembly aceita a sintaxe do emu8086 e do NASM.
- Assembly também nos Arduinos e em todos os ESPs. No "Novo código", escolha C++, MicroPython ou Assembly.
- Aba Registradores em todas as placas: processador, flags, memória, pilha, periféricos e variáveis mudando durante o programa. Toque em um valor ou em um bit para mudar.
- Passo a passo, pontos de parada e animação, em assembly, C++ e MicroPython.
- Uno, Nano e Mega rodam `.hex`, com o programa desmontado ao lado. No Windows, "Simular o compilado" roda no circuito o que o compilador gerou.
- `machine.mem32`, `mem16` e `mem8` do MicroPython leem e escrevem os registradores.
- Em C++ e Python os registradores do processador do ESP não aparecem, porque o programa é interpretado. O pé da aba diz o que é real e o que é aproximado.

## 2.13.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/baf5e80324543570c3697b69a7ce6bd2ab20d383/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/baf5e80324543570c3697b69a7ce6bd2ab20d383/Bancada.apk)

- MicroPython: programe o ESP32 e o ESP8266 em Python. Ao criar um código, escolha C++ ou MicroPython.
- Os programas .py rodam no circuito simulado: pinos, PWM, ADC, I²C, SPI, serial, interrupções, timers, asyncio, Wi-Fi, NeoPixel, DHT, DS18B20 e arquivos. Os erros são explicados em português, com a linha.
- No Windows, o app instala o MicroPython na placa e envia os programas pelo USB, sem instalar mais nada.
- Bibliotecas em Python para LCD I²C, OLED, HC-SR04, servo, MPU6050 e BMP280, e dois circuitos prontos.
- Serial com "Parar programa" e "Rodar de novo", e o sinal >>> para testar comandos.
- A gravação do MicroPython ainda não foi testada em uma placa de verdade.

## 2.12.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/e00e87506d9e8407c19f8009cf393923a7705324/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/e00e87506d9e8407c19f8009cf393923a7705324/Bancada.apk)

- Contas em LaTeX nos exercícios, nas calculadoras, nos simuladores, no relatório e na ajuda.
- Teclado matemático nos campos de número e de equação, com fração, potência e raiz montadas na tela.

## 2.11.1 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/7bb93d6ff505e6c390638c93f326b56f23a85457/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/7bb93d6ff505e6c390638c93f326b56f23a85457/Bancada.apk)

- Bode: equações mais legíveis no celular e rótulos dos cortes mais claros.

## 2.11.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/f863fabc7fd650268cebfc169d93025ea4dcb61e/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/f863fabc7fd650268cebfc169d93025ea4dcb61e/Bancada.apk)

- Tela Python: escreva e rode programas em Python dentro do app, com câmera e visão computacional (OpenCV e MediaPipe, para mãos, gestos, corpo, rosto e objetos). As imagens não saem do aparelho.
- Python com a placa: converse pela serial com um circuito da Bancada ou, no Windows, com a placa ligada pela USB.
- O Python e as bibliotecas são baixados uma vez, dentro do app, e depois funcionam sem internet.
- Bode completo: H(s), frequências de corte, ressonância, margens, curva de cada termo, traçado passo a passo e tabela. Na Bancada, H(s) sai do circuito montado.
- Equações do Bode em LaTeX, com botão de copiar.
- No Android, esta versão pede uma confirmação para instalar, por causa da permissão da câmera.

## 2.10.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/748f9997fc782fd01327fe892590cc9ae4cb0424/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/748f9997fc782fd01327fe892590cc9ae4cb0424/Bancada.apk)

- Tela Praticar: 124 exercícios em 41 matérias, com valores sorteados a cada vez, dicas e resolução passo a passo. Cada matéria do Início leva aos exercícios dela.
- Modo prova: escolha as matérias, responda com o tempo correndo e veja a nota no fim.
- Caça ao defeito: 19 circuitos com uma peça estragada. Meça, descubra qual é e diga o que ela tem.
- Progresso guardado no aparelho e, para quem entra com a conta, sincronizado.
- Correção: a corrente mostrada em diodos e zeners saía maior do que a real em alguns circuitos.

## 2.9.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/1cd45b0d0ded8bdc8d4d84e63794324e2bf178f9/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/1cd45b0d0ded8bdc8d4d84e63794324e2bf178f9/Bancada.apk)

- Início novo no computador: recentes no alto e as matérias do período em uma fila, cada uma com seu desenho.
- Celular redesenhado: último circuito no alto, tela Explorar com busca, simuladores com o desenho fixo e abas, e barra da Bancada embaixo, perto do polegar.

## 2.8.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/5e9956c81b8be28d71d148bd35941217815e42c6/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/5e9956c81b8be28d71d148bd35941217815e42c6/Bancada.apk)

- Tela Placa: transforme o circuito da Bancada em uma placa de circuito impresso. Posicione as peças e faça as trilhas à mão ou no automático.
- Conferência de erros da placa e lista de compras, sem preços.
- Exportação em Gerber, em KiCad e em desenho no tamanho real, para fazer a placa em casa. O app avisa quais medidas conferir na peça antes de fabricar.

## 2.7.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/0143288635221238817101624f712353c4044e47/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/0143288635221238817101624f712353c4044e47/Bancada.apk)

- Wi-Fi simulado: os ESPs entram em uma rede dentro do app com o mesmo código da placa, sem internet. Servidor web, HTTPClient, MQTT com PubSubClient e JSON com ArduinoJson.
- Aba Rede na Bancada: abra a página que a placa serve, troque mensagens MQTT e veja cada pacote. Mude senha, distância e respostas de exemplo com a simulação rodando.
- Internet de verdade só se você ligar, e ela volta a desligar quando o app fecha.
- Dois exemplos: uma página que acende o LED e duas placas conversando por MQTT.

## 2.6.0 (24/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/036cc2e6be90b8871abf0ea25fe104123a01a812/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/036cc2e6be90b8871abf0ea25fe104123a01a812/Bancada.apk)

- Relatório: etapa "Simulado x medido". O app simula o circuito, sobrepõe a medida do laboratório e calcula o erro ponto a ponto, com a incerteza do instrumento e a tolerância dos componentes.
- As medidas entram por CSV do osciloscópio (Rigol, Tektronix e outros com colunas de tempo e tensão), coladas da planilha, anotadas à mão ou de um projeto. As curvas no tempo se alinham sozinhas.
- Pistas da causa da diferença: deslocamento, escala, forma, ponta em ×10 e qual componente estaria fora do valor. Gráfico, tabelas e texto entram na prévia, no PDF, no LaTeX e no Markdown.

## 2.5.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/34aaae428c21fd5368caed7a09fb08c98553308e/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/34aaae428c21fd5368caed7a09fb08c98553308e/Bancada.apk)

- O app se atualiza sozinho: baixa em segundo plano e entra na próxima abertura, sem clique e sem fechar o que está aberto. No Windows, o próprio programa também se troca.
- Protoboards à vontade: acrescente pequenas, médias ou grandes, arraste com as peças e ligue uma na outra.
- O painel de baixo da bancada minimiza, e o app lembra. Bancada em tela cheia pelo botão ou F11, e Esc sai.
- Compilador placa por placa, com o tamanho de cada download e o que já está no computador. Dá para apagar uma placa só.
- Crie e edite componentes em JSON. O erro mostra a linha, e o desenho acompanha o texto.
- Ajustes em assuntos separados: tema automático, opções da bancada, atalhos, histórico de versões e seus dados.

## 2.4.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/02322fcaa0925cd765abc337b27ed3fca6e89528/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/02322fcaa0925cd765abc337b27ed3fca6e89528/Bancada.apk)

- Botão "?" em cada tela, aba, painel, simulador, calculadora e gráfico: o que é em palavras simples, para que serve, passo a passo e um exemplo. Funciona sem internet.
- Corrigido: "Equação diferencial" e "Curto e proteção" podiam se misturar com as fichas de mesmo nome interno de outra matéria.

## 2.3.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/99a734a22e858930407618293ba4225144d03b63/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/99a734a22e858930407618293ba4225144d03b63/Bancada.apk)

- Aba JSON na Bancada: edite peças, valores e conexões em texto, como no Wokwi. O desenho acompanha, e o texto acompanha o desenho.
- Um erro no texto mostra a linha e o motivo, e o circuito continua com a última versão certa.
- Consulta de peças e pinos, com modelos para copiar.
- Abre o diagram.json do Wokwi e avisa quais peças não têm equivalente.

## 2.2.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/dbe18c0124c4d420664581b51b6be9387c34a05f/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/dbe18c0124c4d420664581b51b6be9387c34a05f/Bancada.apk)

- Programas com pastas, como no PlatformIO: include, src, lib e platformio.ini, com abas no editor.
- Crie, renomeie, mova e apague arquivos e pastas. Traga as suas bibliotecas para lib.
- Abra projetos do PlatformIO e exporte os seus em .zip.
- O editor completo também fica na aba Código do circuito: compilar, gravar na placa, porta COM, bibliotecas e serial, no mesmo programa que você simula.

## 2.1.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/1aa11703015ffb12cf9b0b5eac5a7ece9925643c/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/1aa11703015ffb12cf9b0b5eac5a7ece9925643c/Bancada.apk)

- Nova visualização Protoboard, com todos os componentes redesenhados. Puxe fios à mão: curvos, retos ou em ângulo reto, na cor que quiser.
- 40 simuladores novos (84 no total), do 3º período às optativas.
- Módulo LoRa Ebyte E220-900T30D, com a biblioteca LoRa_E220.h e um exemplo de duas placas conversando.
- As placas trocam mensagens pela serial: Serial1, Serial2 e SoftwareSerial.
- No Windows: editor com vários arquivos, bibliotecas suas, escolha da porta COM, compilar e gravar com o compilador do próprio app.

## 2.0.0 (23/12/2026)

[Windows](https://github.com/Ferncout/bancada-app/raw/634ce2ce82da6992e2ddb4562acc406aff2426c6/Bancada.exe) · [Android](https://github.com/Ferncout/bancada-app/raw/634ce2ce82da6992e2ddb4562acc406aff2426c6/Bancada.apk)

- 44 simuladores interativos, em todas as matérias.
- Bancada com 173 componentes, em visual realista ou diagrama.
- Projetos: circuitos, medições, relatórios e tarefas no mesmo lugar.
- Relatório guiado, com experimentos prontos, prévia e PDF.
- Atualização pelo próprio app, que pode ser desligada.
- Login opcional para ter os mesmos dados no computador e no celular.
