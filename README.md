# Video Downloader

Download de videos via linha de comando usando `yt-dlp`.
Compativel com YouTube, Instagram, Twitter/X, Facebook, Vimeo e centenas de outros sites.

## Setup

```bash
chmod +x setup.sh
./setup.sh
```

## Uso

1. Edite o arquivo `.env` com o link do video:

```env
VIDEO_URL=https://www.youtube.com/watch?v=SEU_VIDEO
OUTPUT_DIR=./downloads
FORMAT=best
```

2. Execute:

```bash
source venv/bin/activate
python download.py
```

## Variaveis de ambiente (.env)

| Variavel     | Descricao                          | Padrao        |
|--------------|-------------------------------------|---------------|
| `VIDEO_URL`  | Link do video para download         | (obrigatorio) |
| `OUTPUT_DIR` | Diretorio de destino dos downloads  | `./downloads` |
| `FORMAT`     | Formato do video (yt-dlp format)    | `best`        |

### Formatos comuns

- `best` - melhor qualidade disponivel
- `bestvideo+bestaudio` - melhor video + melhor audio (merge automatico)
- `bestvideo[height<=720]+bestaudio` - limitar a 720p
- `bestaudio` - somente audio
