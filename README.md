# 🇧🇷 Vera Cruz — o primeiro nome do Brasil

**O Brasil inteiro em 3D, num motor gráfico próprio.** Serras, chapadas e vales em relevo de verdade, imagem de satélite, o sol na posição real de agora (nascer, pôr do sol e noite com as luzes das cidades) e voos de câmera narrados pelos lugares mais bonitos do país.

🔗 **Acesse:** https://jmarcelogomesparreira-ship-it.github.io/Vera-Cruz-o-primeiro-nome-do-Brasil/

> A ideia é ir além do Google Earth no que ele é fraco no Brasil: fora das capitais, ele é uma foto chapada. Aqui o mapa vai ganhar árvores 3D por bioma, rios com água viva, a estação do ano real e informação sobre cada pedaço do país.

## Motor próprio (Parte 2)

O Vera Cruz não usa mapa pronto: ele tem um **renderizador 3D próprio** escrito em Three.js, montado peça por peça como os grandes globos digitais funcionam por dentro.

| Peça | O que faz | Status |
|---|---|---|
| 1. Ladrilhos em árvore | O Brasil é picado em quadradinhos (quadtree). Perto da câmera, cada um se divide em 4 com mais detalhe; longe, junta e libera memória. Fila de carregamento por distância | ✅ |
| 2. Malha do relevo | Cada ladrilho vira uma malha 3D com a altitude real, normais calculadas pelo relevo, "saia" nas bordas contra frestas e a foto de satélite costurada em cima (até 16 fotos por ladrilho) | ✅ |
| 3. Céu e sol | Céu por espalhamento da luz (modelo de Preetham), sol na posição astronômica real, reflexo do céu nas superfícies, sombras, neblina com a cor do horizonte, espaço com estrelas lá do alto | ✅ |
| Curvatura da Terra | O chão desce conforme a distância, como na Terra de verdade (o horizonte aparece sozinho) | ✅ |
| Só o Brasil | Máscara feita com o contorno do IBGE: fora do país fica escuro e nem carrega detalhe | ✅ |
| 4. Água viva | Rios e represas com reflexo e ondas | ⏳ |
| 5. Prédios 3D | Altura dos prédios do Overture Maps | ⏳ |
| 6. Vegetação 3D | Árvores por bioma (MapBiomas) | ⏳ |

### O que já dá para fazer

- 🌍 Abertura do espaço, com estrelas, e mergulho até o Brasil
- 🎬 12 destinos com voo de câmera em arco: Veadeiros, Roraima, Rio, Itaimbezinho, Diamantina, Lençóis, Iguaçu, Serra do Mar, Encontro das Águas, Noronha e o Rio Grande em Iturama
- ☀️ Hora do dia: nascer do sol, meio-dia, tarde, pôr do sol ou hora real
- 🏔️ Altura das montanhas de 1× a 3×
- 📺 Passeio automático com legenda e narração em voz
- 🔎 Voar até qualquer um dos 5.570 municípios
- 👆 Toque no relevo para ver cidade, altitude e posição do sol
- 🪶 Modo leve para celular simples

A primeira versão, feita com MapLibre, continua em [`v1-maplibre.html`](v1-maplibre.html).

### Fontes (tudo gratuito, sem chave)

- Relevo: AWS Terrain Tiles (Terrarium)
- Imagem de satélite: Esri World Imagery
- Divisas, contorno e municípios: IBGE
- Motor: [Three.js](https://threejs.org)

Feito por **Marcelo José Gomes Parreira** · Iturama/MG · Faz parte da série de projetos com dados públicos, ao lado do [Raio-X do Clima](https://github.com/jmarcelogomesparreira-ship-it/raiox-do-clima) e do [Raio-X da Cana](https://github.com/jmarcelogomesparreira-ship-it/raiox-da-cana).
