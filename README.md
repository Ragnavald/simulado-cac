# Simulado CAC

Site de estudo para a prova teórica de capacidade técnica para manuseio de arma de fogo (CAC/PF). É uma página única, sem servidor: tudo roda no navegador e o progresso fica salvo no próprio navegador de cada pessoa.

O que o site tem:

- **Simulado da prova:** 20 questões na divisão do regulamento (6 de normas de segurança, 6 de nomenclatura e funcionamento, 5 de legislação, 3 de conduta no estande), aprovação com 12 acertos, gabarito comentado no fim. Abre direto na prova, como um caderno em PDF: folhas A4 que vão sendo desenhadas enquanto a pessoa rola, alternativas marcadas com caneta azul e folha de respostas ao lado (no celular, numa gaveta).
- **Prova anterior:** a prova de seleção do IAPEN/AP para o curso de instrutor de armamento e tiro, com as 35 questões na ordem original, no mesmo formato de caderno.
- **Treino por tema:** escolha de temas, tipo e quantidade, com a explicação logo após cada resposta.
- **Revisar erros:** as questões erradas voltam até a pessoa acertar.
- **Partes da arma:** desenhos do revólver e da pistola para completar com o nome das peças.
- **Banco de questões:** consulta com busca e filtros.
- **Imprimir simulado:** monta um caderno em folhas A4 para fazer no papel (simulado sorteado ou prova anterior), com folha de respostas e gabarito no fim, só as respostas ou comentado. Imprime ou salva em PDF pela janela de impressão do navegador.

## Como publicar

O site pronto é [`site/index.html`](site/index.html). Basta hospedar esse arquivo em qualquer lugar que sirva páginas estáticas (GitHub Pages, Netlify etc.) ou abri-lo direto no navegador.

## Como alterar

| Arquivo | O que é |
|---|---|
| `questoes_cac.json` | Banco original de questões |
| `questoes_complementares.json` | Questões complementares escritas para ampliar estande, segurança e legislação (revisar antes de divulgar) |
| `assets/grupos.json` | Questões que cobram o mesmo assunto; o sorteio usa no máximo uma de cada grupo por prova |
| `assets/provas.json` | Provas anteriores oferecidas na íntegra: título, duração e os ids do banco em cada seção, na ordem original |
| `assets/revolver.png`, `assets/pistola.png` | Imagens originais dos desenhos |
| `prep_images.py` | Apaga os nomes das peças nas imagens e define onde fica cada lacuna |
| `template.html` | Layout, estilos e código do site |
| `build.py` | Junta tudo e gera o site |

Depois de mudar qualquer arquivo, gere o site de novo (precisa de Python 3; `prep_images.py` também precisa do Pillow):

```bash
python prep_images.py   # só se mudar as imagens ou as lacunas
python build.py
```

O `build.py` gera `site/index.html` e `simulado-cac.html` (a mesma página, sem o cabeçalho HTML, usada na publicação como Artifact do Claude).

## Pedido de apoio (Pix)

A chave Pix aparece no rodapé e na tela de resultado. Além disso, uma janela pede apoio ao fim de um simulado, prova ou treino, só para quem já respondeu 30 questões no total e pelo menos 10 na sessão que terminou. Depois de aparecer, ela some por 7 dias, ou por 90 se a pessoa copiar a chave ou clicar em "Já apoiei". A chave fica em `PIX_KEY`/`PIX_LABEL` e esses números em `APOIO`, no começo do script em `template.html`.

## Simulado impresso

Todas as folhas impressas trazem no rodapé o endereço do site, os direitos autorais e o número da página. O endereço fica em `SITE_URL` e o texto de direitos autorais em `COPYRIGHT`, no começo do script em `template.html`. O simulado sorteado ganha um código (por exemplo, "Simulado nº 3C523") impresso em todas as folhas, para cada caderno ficar com o seu gabarito; o último sorteio fica salvo no navegador, para dar para reimprimir o mesmo caderno. A página também abre direto pelo endereço com `#imprimir` no fim.

## Aviso

Material de estudo independente, sem vínculo com a Polícia Federal. Confira sempre a legislação em vigor. Antes de tornar o site público, confirme que você pode usar as imagens dos desenhos.
