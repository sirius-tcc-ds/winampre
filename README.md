# Winamp 2.91 Web Player

Reprodutor de áudio web inspirado no clássico Winamp 2.91, com janelas flutuantes modulares, equalizador de 10 bandas, visualizador em tempo real e suporte a temas e pacotes `.wsz`.

## Funcionalidades

- **Janelas modulares:** arraste as barras de título para mover e encaixar as janelas (`WINAMP 2.91`, `WINAMP EQUALIZER` e `WINAMP PLAYLIST`), recolher em modo *shade* ou ocultar EQ e Playlist.
- **Áudio e demonstração:** carregue ficheiros de áudio locais (`.mp3`, `.wav`, `.ogg`, etc.) pelo botão `+ ADD` / `EJ` ou arrastando para a janela, ou teste as faixas sintetizadas em `SYNTH DEMO`.
- **Controlos de reprodução:** tocar, pausar, parar, anterior, próxima, barra de busca, volume, balanço, aleatório (`SHUF`), repetir (`REP`) e alternância entre tempo decorrido e restante.
- **Equalizador de 10 bandas:** ajuste de pré-amplificador e frequências de `60Hz` a `16kHz` com visualização da curva e *presets* (*Flat*, *Rock*, *Pop*, *Techno*, *Classical* e *Bass Boost*).
- **Visualizador:** alterna entre analisador de espectro (`SPEC`) e osciloscópio (`WAVE`) ao clicar no display.
- **Skins e personalização:** troca entre temas predefinidos, cor personalizada do LED e importação de *skins* `.wsz` via `JSZip`.

## Como usar

1. Faça o download ou clone o repositório.
2. Abra o ficheiro `index.html` num navegador moderno (ou aceda através do GitHub Pages, se ativado).

## Tecnologias

- HTML5 e CSS3
- JavaScript (Web Audio API e HTML5 Audio)
- [JSZip](https://stuk.github.io/jszip/) para leitura de ficheiros `.wsz`

## Licença

Este projeto está sob a licença MIT. Veja o ficheiro `LICENSE` para mais detalhes.
