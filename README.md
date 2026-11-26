# MapIt

Pessoas desaparecem em Coordenópolis e deixam pares de coordenadas como pista. Na pele da detetive Lara Coord, use o mapa para traçar rotas, reunir cinco evidências e chegar a *A Voz* antes que o tempo acabe.

**Equipe** — Felippe Kleimmann, Cristiano Castanheira e Ricardo Macedo.

## Entrega N3

- [Apresentação comentada · 10 min 42 s](https://cdn.jsdelivr.net/gh/maccedofilho/MapIt@n3/entrega/Apresentacao_MapIt.mp4) · [Baixar MP4](https://raw.githubusercontent.com/maccedofilho/MapIt/n3/entrega/Apresentacao_MapIt.mp4)
- [Trailer narrativo · 1 min](https://cdn.jsdelivr.net/gh/maccedofilho/MapIt@n3/entrega/Trailer_MapIt.mp4) · [Baixar MP4](https://raw.githubusercontent.com/maccedofilho/MapIt/n3/entrega/Trailer_MapIt.mp4)
- [Jogo offline e documentação · ZIP](https://raw.githubusercontent.com/maccedofilho/MapIt/n3/entrega/MapIt_N3.zip)

## Abrir o jogo

1. Baixe e extraia o ZIP. Se já clonou o repositório, abra a pasta do projeto.
2. Dê dois cliques em `index.html` ou abra esse arquivo pelo menu de um navegador atualizado.
3. No menu, abra **Como jogar · Caderno de Lara** para ver um exemplo. Escolha **Iniciar investigação** quando quiser começar a contagem do tempo.

O jogo funciona offline. O HTML contém os estilos, a lógica em JavaScript, o mapa em Canvas e os sons gerados pela Web Audio API. Para servir a mesma versão em um navegador via HTTP local, execute `python3 -m http.server 8000 --bind 127.0.0.1` dentro da pasta e abra `http://127.0.0.1:8000/`.

## Jogar

| Ação | Controle |
| --- | --- |
| Identificar o trajeto | Leia A, a posição atual de Lara, e B, o destino, no painel do caso. Clique ou toque no mapa para inspecionar uma coordenada. |
| Seguir uma rota | Digite a distância em linha reta e use **Calcular rota** ou **Enter**. Para decimais, use vírgula ou ponto. |
| Pedir ajuda | Use **Pedir dica**. Cada caso oferece duas dicas. |
| Ajustar o som | Use o botão **Som** abaixo do mapa. |
| Iniciar outra partida | No resultado, selecione **Jogar novamente** ou **Voltar ao menu**. |

No primeiro caso, a detetive está em (−2, 0) e precisa chegar a (4, 0). Como só a coordenada horizontal muda, a distância é 4 − (−2) = **6**. Em uma diagonal, use **d = √(Δx² + Δy²)**. Se errar, o relógio perde oito segundos. Leia a posição de Lara antes de tentar de novo.

Acompanhe as evidências no painel. Vença os cinco casos dentro do tempo de cada um para concluir a investigação. O resultado mostra os casos resolvidos, os erros e as dicas usadas.

## Continuar mais tarde

Ao começar um caso, o jogo guarda um ponto de retomada. Reabra a mesma cópia do jogo no mesmo navegador e escolha **Continuar**. A partida volta ao início daquele caso, com seu tempo integral e duas dicas. As evidências e os resultados dos casos anteriores são preservados. Escolha **Nova investigação** para começar do primeiro caso. A retomada entre sessões depende de o navegador permitir armazenamento local.

A história, as coordenadas de cada caso e os ajustes desta versão estão descritos no [documento de design do jogo](GDD.md). A versão ilustrada está disponível em [GDD do MapIt em PDF](GDD_MapIt_N3.pdf).
