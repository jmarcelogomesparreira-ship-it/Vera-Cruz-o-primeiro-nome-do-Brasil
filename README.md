# 🇧🇷 Vera Cruz — o primeiro nome do Brasil

**O Brasil inteiro em 3D, com cara de filme.** Serras, chapadas e vales em relevo de verdade, imagem de satélite, o sol na posição real de agora (nascer, pôr do sol e noite com as luzes das cidades) e voos de câmera narrados pelos lugares mais bonitos do país.

🔗 **Acesse:** https://jmarcelogomesparreira-ship-it.github.io/vera-cruz-o-primeiro-nome-do-brasil/

> A ideia é ir além do Google Earth no que ele é fraco no Brasil: fora das capitais, ele é uma foto chapada. Aqui o mapa vai ganhar árvores 3D por bioma, rios com água viva, a estação do ano real e informação sobre cada pedaço do país.

## O que já dá para fazer (Etapa 1)

- 🌍 **Abertura de cinema**: o globo gira no espaço e a câmera mergulha até o Brasil
- 🏔️ **Relevo 3D** do país inteiro, com altura das montanhas ajustável (1× a 3×)
- ☀️ **Sol na posição real**: céu, sombras e cores mudam com a hora. Dá para arrastar a hora do dia ou pular para o nascer do sol, o pôr do sol e a noite (com as luzes das cidades vistas do espaço pela NASA)
- 🎬 **12 destinos com voo de câmera**: Chapada dos Veadeiros, Lençóis Maranhenses, Cataratas do Iguaçu, Rio de Janeiro, Pantanal, Encontro das Águas, Monte Roraima, Chapada Diamantina, Itaimbezinho, Fernando de Noronha e o Rio Grande em Iturama
- 📺 **Passeio automático**: faixas de cinema, legendas e narração em voz, passando por todos os destinos
- 🔎 **Voar até qualquer um dos 5.570 municípios**, com busca sem acento
- 👆 **Toque em qualquer ponto** para ver estado, cidade mais próxima, altitude e posição do sol
- 🛸 Modo órbita, 📍 minha localização e 🪶 modo leve para celular simples
- 🔗 Link direto para um destino, ex.: `?lugar=veadeiros`

## Etapas

- [x] **Etapa 1**: Brasil em 3D (relevo, satélite, céu, sol real, noite, voos e passeio narrado)
- [ ] **Etapa 2**: água viva nos rios e represas (reflexo e movimento)
- [ ] **Etapa 3**: vegetação 3D por bioma (MapBiomas): mata, Cerrado, veredas, eucalipto, cana
- [ ] **Etapa 4**: estação do ano real (índice de vegetação), nuvens do dia e chuva
- [ ] **Etapa 5**: "toca e descobre": bioma, rios, áreas protegidas, bichos e plantas vistos no lugar

## Como funciona

Tudo roda no navegador de quem acessa, sem servidor e sem chave de API.

| Parte | Fonte |
|---|---|
| Motor 3D (globo, relevo, céu) | [MapLibre GL JS](https://maplibre.org) |
| Relevo | AWS Terrain Tiles (Terrarium) |
| Imagem de satélite | Esri World Imagery |
| Luzes da noite | NASA Black Marble (GIBS) |
| Divisas e municípios | IBGE |
| Posição do sol | Cálculo astronômico no próprio navegador |

Feito por **Marcelo José Gomes Parreira** · Iturama/MG · Faz parte da série de projetos com dados públicos, ao lado do [Raio-X do Clima](https://github.com/jmarcelogomesparreira-ship-it/raiox-do-clima) e do [Raio-X da Cana](https://github.com/jmarcelogomesparreira-ship-it/raiox-da-cana).
