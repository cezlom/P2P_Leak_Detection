# SIMIG — Monitoramento preditivo de vazamentos em redes de gases medicinais (ESP32/ESP8266 + AWS + IA)

Prova de conceito (PoC), validada em bancada de laboratório com ar comprimido, para a detecção e a localização de vazamentos em redes de oxigênio hospitalar. A arquitetura é distribuída, com nós de borda autônomos que publicam telemetria via MQTT, e combina:

- **Firmware do nó** (`esp32.ino`): aquisição de pressão, vazão e temperatura, alarme local e telemetria.
- **Backend AWS Lambda + DynamoDB** (`lambda_function.py`): cálculo do atributo wavelet, classificação e escore heurístico de epicentro.
- **Treinamento e avaliação** (`oxygen_leak_detection.ipynb`, `train_model.py`).
- **Modelo treinado** (`model.joblib`, `scaler.joblib`).
- **Dados dos ensaios** (`Laboratorio/`).

## Estrutura do repositório

```
├── esp32.ino                     Firmware do nó (configure rede e endpoint antes de gravar)
├── lambda_function.py            Função AWS Lambda (inferência e diagnóstico topológico)
├── oxygen_leak_detection.ipynb   Notebook de treinamento, avaliação e comparação com LSTM
├── train_model.py                Script de treinamento local
├── run_train.sh / run_train.bat  Atalhos para executar o treinamento
├── model.joblib / scaler.joblib  Modelo exportado e padronizador
├── requirements.txt
└── Laboratorio/
    ├── Treinamento_DWNN/             Dados usados para treinar o modelo exportado
    ├── Estanqueidade_E_Vazamentos/   Cenários A e B (teste externo)
    └── LAB1/ … LAB4/                 Laboratórios 1 a 4 (diagnóstico topológico)
```

## Dados

Todos os arquivos `Dados_*.csv` e os de `Treinamento_DWNN/` têm as colunas `Sensor`, `Pressao` (bar), `Wavelet` e `Status_IA`, e estão gravados **do registro mais recente para o mais antigo** (inverta a ordem para obter a sequência cronológica). Esses arquivos não têm carimbo de tempo; o intervalo de publicação foi de 5 s por nó.

### `Laboratorio/Treinamento_DWNN/` — treinamento do modelo exportado (6.599 amostras)

| Arquivo | Conteúdo | Uso |
|---|---|---|
| `dados_normais_consolidados.csv` | 5.504 leituras de operação normal (nós ESP_01 e ESP_04, 6,02 a 6,24 bar) | Classe normal |
| `Sensor 1 e 4 sem vazamentos.csv` | Registro bruto do ensaio de estanqueidade que originou o arquivo acima | Origem da classe normal |
| `3_sensores_vazamento em 5.csv` | Cenário C: vazamento moderado, três nós (672 leituras, mínimo de 2,91 bar) | Classe falha |
| `3_sensores_furo_grande em 5.csv` | Cenário D: ruptura crítica, três nós (423 leituras, mínimo de 1,16 bar) | Classe falha |

`dados_normais_consolidados.csv` é idêntico a `Estanqueidade_E_Vazamentos/dados_Estanque_consolidados.csv`.

### `Laboratorio/Estanqueidade_E_Vazamentos/` — Cenários A e B (teste externo)

| Arquivo | Conteúdo |
|---|---|
| `Dados_SemVazamento.csv` | Cenário A: sistema estanque (1.578 registros) |
| `Dados_Vazamento.csv` | Cenário B: vazamento induzido, de 5,7 a 2,5 bar (6.437 registros) |

**Atenção:** esses dois ensaios foram conduzidos com **um único nó (ESP_01) na linha pressurizada**. Os nós ESP_04 e ESP_05 estavam ligados, mas fora da linha, e registraram 0,0 bar em todos os seus 5.343 registros, que devem ser desconsiderados. Os registros válidos são os 2.672 do ESP_01 (526 no Cenário A e 2.146 no Cenário B).

### `Laboratorio/LAB1` a `LAB4` — diagnóstico topológico

Exportações do CloudWatch Logs Insights (colunas `@timestamp` e `@message`), com a telemetria bruta em JSON de cada nó: ruptura em extremidade da rede (LAB1), colapso sistêmico com um nó desconectado (LAB2), vazamento na origem (LAB3) e falha em ramal compartilhado (LAB4).

## Como funciona

1. **Borda:** cada nó lê os sensores a cada 200 ms e publica a telemetria a cada 5 s no AWS IoT Core (MQTT sobre TLS). O alarme local é acionado quando a pressão permanece abaixo de 3,0 bar por 1 s, independentemente da nuvem.
2. **Atributo wavelet:** a Lambda calcula `W = cD[-1]` da DWT `db1` sobre uma janela de dez valores, formada por nove valores de referência em 5,0 bar e pela leitura atual. Nessa configuração, `W = (5,0 − P)/√2`.
3. **Classificador:** Perceptron Multicamada (64-32-16, `tanh`, Adam) com entrada `[Pressao, Wavelet]` e saída binária (normal ou falha).
4. **Diagnóstico topológico:** regras heurísticas combinam as leituras dos nós nos últimos dois minutos e atribuem a cada um um escore de 0 a 99% de ser o epicentro. O escore não é uma probabilidade calibrada.

## Como reproduzir

```bash
pip install -r requirements.txt
```

- **Treinamento:** execute `oxygen_leak_detection.ipynb` (Google Colab ou local) com os arquivos de `Laboratorio/Treinamento_DWNN/` no diretório de trabalho. O notebook gera `model.joblib` e `scaler.joblib`.
- **Teste externo:** aplique o modelo aos registros do ESP_01 em `Dados_SemVazamento.csv` e `Dados_Vazamento.csv`, com rótulo de falha para pressão inferior a 5,5 bar. Resultado esperado: 730 verdadeiros negativos, 0 falsos positivos, 128 falsos negativos e 1.814 verdadeiros positivos.

Dependências principais: Python 3.10+, `numpy`, `pandas`, `scikit-learn`, `joblib` e `PyWavelets`. A comparação com a LSTM usa também `tensorflow`.

## Configuração do firmware

Antes de gravar o `esp32.ino`, preencha `WIFI_SSID`, `WIFI_PASS` e `AWS_IOT_ENDPOINT` e copie os certificados do dispositivo para `/certs/`. **Não publique credenciais reais no repositório.**

## Observações sobre o ecossistema AWS

A PoC foi concebida e validada na AWS (IoT Core, Lambda e DynamoDB). Fora desse ambiente podem ocorrer pequenas divergências, ligadas a versões de dependências, ao formato do evento recebido pela Lambda, à serialização no DynamoDB (`Decimal` em vez de `float`) e ao caminho dos arquivos do modelo. Para uso em produção, recomenda-se substituir o `Scan` do DynamoDB por `Query` com chaves e índices.

## Limitações

Validação restrita a bancada, com uma execução por cenário. O rótulo de falha é definido pela pressão, que também é entrada do classificador. O classificador não foi executado em microcontrolador.
