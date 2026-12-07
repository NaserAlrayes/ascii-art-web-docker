# ascii-art-web-docker

![Go](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Reboot01](https://img.shields.io/badge/Reboot01-Go%20track-111111)

The [ascii-art-web-stylize](https://github.com/NaserAlrayes/ascii-art-web-stylize) website, packaged to run in a Docker container.

## Run with Docker

```bash
docker build -t ascii-art-web .
docker run -d -p 8080:8080 --name ascii-art-web ascii-art-web
```

Then open http://localhost:8080

Stop and clean up:

```bash
docker stop ascii-art-web && docker rm ascii-art-web
```

## Run without Docker

```bash
go run .
```

## The Dockerfile

```dockerfile
FROM golang:1.26-alpine
LABEL project="ascii-art-web-docker" authors="nalrayes, kalbuain"
WORKDIR /app
COPY . .
RUN go build -o server .
EXPOSE 8080
CMD ["./server"]
```

- Uses the small Alpine Go image.
- Adds `LABEL` metadata to the image, as the project asks.
- The server listens on `:8080` (all interfaces), so the container port can be published to the host.

## Features

- Three banner fonts: **standard**, **shadow** and **thinkertoy**
- Text up to 50 characters, with multi-line input
- Styled error page for 400, 404, 405 and 500
- Standard library only: `net/http` and `html/template`

## Project structure

```
ascii-art-web-docker/
├── Dockerfile
├── main.go             starts the server
├── handlers.go         page, form, style and error handlers
├── functions/          loads banners and builds the ASCII art
├── art/                banner font files
├── templates/          index.html and error.html
└── style/              CSS
```

## Authors

- **Naser Alrayes** (nalrayes)
- **Khalid Albuainain** (kalbuain)

Built at [Reboot01](https://reboot01.com) in Bahrain, part of the 01 Edu curriculum.
