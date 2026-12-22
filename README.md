# Vazão por Veio & Dimensionamento de Válvula

Pacote contendo a interface web interativa em NiceGUI (`app_nicegui.py`) e o motor de cálculo / CLI (`vazao_veio_cli_v2.py`) para cálculo de vazão e velocidade de lingotamento por veio no distribuidor e dimensionamento do diâmetro interno da válvula dosadora.

## Conteúdo do pacote

- `app_nicegui.py` — Interface web interativa (NiceGUI 3.x / 4.x) com SVG em escala, gráfico ECharts de sensibilidade, presets rápidos, comando CLI equivalente em tempo real e comparação de cenários com exportação CSV.
- `vazao_veio_cli_v2.py` — Motor de cálculo importado pela interface web e executável de forma independente via linha de comando ou modo interativo (usa apenas a biblioteca padrão do Python).
- `requirements.txt` — Dependências Python da interface web.
- `README.md` — Instruções de instalação e uso.

## Requisitos

- Python 3.11+ (requisito do NiceGUI 4.x).

## Instalação

```bash
python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows (PowerShell):
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

## Execução

### Interface Web (NiceGUI)

```bash
python app_nicegui.py
```

Por padrão, o servidor sobe em `http://127.0.0.1:8080`. É possível configurar via variáveis de ambiente:

- `HOST` (padrão: `127.0.0.1`)
- `PORT` (padrão: `8080`)
- `NICEGUI_RELOAD=1` (ativa auto-reload durante desenvolvimento)

### CLI / Modo interativo (sem dependências externas)

```bash
# Modo interativo
python vazao_veio_cli_v2.py

# Exemplo direto (tarugo quadrado)
python vazao_veio_cli_v2.py direto --d0 18 --h 1400 --secao quadrado --lado 130

# Exemplo inverso (beam blank com 5 veios e 2 bocais por veio)
python vazao_veio_cli_v2.py inverso --vc 1.16 --h 1200 --secao beamblank --bb-h 430 --bb-b 350 --bb-tf 85 --bb-tw 90 --bb-ombro 35 --kc 0.85 --veios 5 --bocais-por-veio 2
```
