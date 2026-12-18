# eco

Lee en voz alta el texto seleccionado en cualquier app de Windows, en local, con [Piper](https://github.com/OHF-Voice/piper1-gpl).

## Instalación

Requiere Windows y Python 3.13.

```powershell
python -m venv .venv
```

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Las voces no están en el repositorio. Descárgalas en `voces/`:

```powershell
.\.venv\Scripts\python.exe -m piper.download_voices es_MX-claude-high en_US-lessac-high --data-dir voces
```

Opcionales: `ca_ES-upc_ona-medium` (catalán) y `pt_PT-tugão-medium` (portugués).

## Uso

```powershell
.\.venv\Scripts\python.exe leer_seleccion.py
```

- **Alt+S**: lee la selección; si ya está leyendo, para.
- **Alt+Q**: sale.

## Licencia

[GPL-3.0](LICENSE). Usa `piper-tts`, que también es GPL-3.0.
