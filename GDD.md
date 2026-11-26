# MapIt

**Documento de design do jogo · Entrega N3**  
Felippe Kleimmann, Cristiano Castanheira e Ricardo Macedo  
Engenharia de Software · Centro Universitário Católica de Santa Catarina, Joinville

## Proposta e público

MapIt é um jogo individual de investigação para navegador. Cada pista traz duas coordenadas. Quem joga determina a distância entre elas e vê a detetive percorrer a rota no mapa. O objetivo é reunir cinco evidências antes que o suspeito escape. A mecânica foi pensada para estudantes do Ensino Médio que estão aprendendo a ler o plano cartesiano e a aplicar o teorema de Pitágoras.

## O caso de Coordenópolis

Pessoas desaparecem em uma cidade desenhada sobre uma malha cartesiana. Os vestígios deixados para trás chegam às mãos de Lara Coord. Filha de um cartógrafo e ex-policial, ela trabalha como detetive particular. Ela parte de um avistamento, segue uma testemunha, busca uma pista no porto e acaba diante das mensagens de uma figura anônima conhecida como *A Voz*. O último par de coordenadas encerra a investigação.

O jogador acompanha a história pelo texto de abertura, pelas descrições de cada caso e pelas mensagens do narrador. Lara é a personagem que aparece no mapa. O alvo B representa o destino da pista em andamento.

## Uma rota por pista

1. O painel do caso apresenta os pontos A e B. A marca a posição atual de Lara e B indica o destino. Cada intervalo da malha vale uma unidade.
2. Quem joga lê o deslocamento horizontal (Δx) e o vertical (Δy). Num mesmo eixo, basta tomar o valor absoluto da diferença. Em uma diagonal, a distância em linha reta é a hipotenusa do triângulo formado pelos dois deslocamentos.
3. O jogador digita a distância e confirma em **Calcular rota** ou com **Enter**. O painel *Verificação* mostra a substituição das coordenadas, a soma dos quadrados e o resultado arredondado.
4. O campo aceita ponto ou vírgula como separador decimal. Uma resposta com diferença de até 0,15 unidade em relação à distância exata conta como acerto. O relógio para, Lara chega a B, recolhe a evidência e o caso seguinte começa.
5. Um erro custa oito segundos. Se ainda houver tempo, o jogador deve usar a nova posição de Lara para calcular a próxima rota. A cada novo caso o relógio recebe o tempo próprio daquela pista.

**Exemplo jogável.** No porto, A = (1, 2) e B = (4, 6). O deslocamento é de 3 unidades para a direita e 4 para cima. A conta dá d = √(3² + 4²) = 5. A fotografia é recolhida quando Lara chega ao destino.

## Os cinco casos

As coordenadas da tabela são as de abertura de cada caso. Os dois primeiros casos trabalham um eixo por vez. O porto introduz uma diagonal com resultado inteiro. Os dois últimos casos exigem lidar com sinais diferentes e resultados aproximados.

| Fase | Caso | A → B | Tempo | Evidência | Desafio inicial |
| --- | --- | --- | --- | --- | --- |
| 1 | O Início | (−2, 0) → (4, 0) | 60 s | Documento | Percorrer 6 unidades na horizontal. |
| 1 | A Testemunha | (0, −1) → (0, 4) | 55 s | Chave | Ler 5 unidades na vertical. |
| 2 | O Porto | (1, 2) → (4, 6) | 60 s | Fotografia | Reconhecer o triângulo 3–4–5. |
| 2 | A Voz | (−3, −2) → (2, 4) | 70 s | Carta | Combinar 5 e 6 unidades, obtendo √61 ≈ 7,81. |
| 3 | Confronto Final | (−4, 3) → (3, −4) | 75 s | Estrela | Combinar duas variações de módulo 7, obtendo √98 ≈ 9,90. |

Ao obter a quinta evidência, o jogador alcança *A Voz* e encerra o caso. Se o tempo acabar, o suspeito foge. Nos dois desfechos, o balanço apresenta casos resolvidos, erros de cálculo e dicas usadas durante a investigação.

## Mapa, interface e som

Coordenópolis aparece em um único mapa, com a origem no centro. Os guindastes e contêineres situam o Porto Industrial no quadrante superior direito. A fonte marca o Centro Histórico no superior esquerdo. As colunas da Vila Acadêmica ficam no inferior esquerdo e os telhados do Distrito Residencial, no inferior direito. O jogador pode clicar na malha para ler uma coordenada. O movimento de Lara depende do valor enviado pelo painel.

A arte do menu apresenta Lara em primeiro plano e a cidade ao fundo, com as ilustrações geradas para o trailer desta edição. A paleta sépia, a névoa e as lanternas âmbar dão ao mapa o aspecto de uma cidade à noite. O destino leva a letra B e a rota aparece em vermelho tracejado. A posição atual, o destino e o tempo também podem ser lidos no painel. O sobretudo e o chapéu identificam Lara durante a animação de caminhada.

O áudio começa ao iniciar a investigação. Um som grave contínuo sustenta a atmosfera, sinais curtos acompanham cálculos e dicas, e uma sequência ascendente marca a coleta de uma evidência. Nos dez segundos finais, o relógio pulsa e emite um alerta. O botão de som permite silenciar a partida. O narrador apresenta as consequências por escrito.

## Continuidade entre sessões

Ao entrar em um caso, o jogo grava um ponto de retomada no armazenamento local do navegador. Se a página for fechada, **Continuar** reabre aquele caso no início, com o relógio cheio e duas dicas disponíveis. As evidências e os totais de erros e dicas dos casos anteriores acompanham a retomada. Concluir os cinco casos encerra o registro dessa investigação.

## Ajustes da versão N3

A comparação parte do arquivo jogável incluído no pacote anterior do MapIt. O plano de trabalho da equipe no Relatório do PAC já identificava a continuidade entre sessões e o refinamento do menu. As mudanças de comportamento abaixo podem ser verificadas jogando as duas versões.

| Situação | Versão anterior | Versão N3 e efeito para quem joga |
| --- | --- | --- |
| Primeira partida | O botão de início levava do texto de abertura ao relógio do primeiro caso. | O Caderno de Lara no menu permite ler os controles e calcular uma diagonal de exemplo antes de gastar tempo. |
| Ajuda para calcular | As duas dicas eram compartilhadas por todos os casos. Pedir duas no mesmo ponto repetia a orientação. | O limite volta a duas a cada caso. A segunda ajuda desenvolve a primeira, permitindo tentar o cálculo em etapas. |
| Recalcular após um erro | A posição do painel mudava, mas a linha no mapa começava na origem antiga. | No primeiro caso, enviar 4 leva Lara de (−2, 0) a (2, 0). O traçado e o painel passam a indicar as duas unidades que faltam até (4, 0). |
| Acompanhar a investigação | O inventário tinha três espaços para cinco casos. | Cinco espaços registram a sequência das evidências. É possível conferir também as coletas dos dois últimos casos. |
| Sair durante uma partida | Reabrir o arquivo levava sempre ao primeiro caso. | **Continuar** recupera o início do caso salvo no mesmo navegador. O jogador preserva os casos já resolvidos. |
| Ler e responder pelo celular | O painel tinha largura fixa ao lado do mapa. | Em telas estreitas, o painel passa para baixo do mapa. O campo de distância aceita 7,81 e 7.81 para a mesma rota. |
