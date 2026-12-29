# Comecei do zero com IA em dezembro. Em 15 dias, criei um curso, uma série de anime e um sistema que posta sozinho

> O primeiro mês é construção, não colheita. Quem desiste na segunda semana nunca vê a curva virar.

No dia **14 de dezembro de 2026**, eu comecei a aprender programação do zero, conversando com uma IA. Sem empresa, sem equipe, sem investimento em anúncio. Só um celular, uma ideia e a decisão de construir em público, um dia de cada vez.

Quinze dias depois, o que existe é isto aqui — tudo criado, publicado ou agendado a partir de uma conversa:

- Um **curso completo de programação** à venda, com página, checkout e área de membros;
- Uma **série de anime** com filme, temporada encerrada e segunda temporada estreando;
- **Dois reels novos por dia** produzidos, narrados e postados automaticamente em quatro plataformas;
- Um **exame final interativo** e uma **simulação de 27 missões** em que o aluno digita o código e vê o site nascer ao vivo;
- E um plano de estudos para 2027 que junta QA, desenvolvimento e IA aplicada.

Este artigo é o resumo honesto do que foi construído, com exemplos e números reais — inclusive a parte que ainda não funcionou.

---

## 1. Protocolo Programação Zero: o curso

A ideia nasceu simples: se eu estava aprendendo programação do zero com ajuda de IA, dava para transformar esse caminho num guia para quem está no mesmo ponto. No dia seguinte ao lançamento, **15 de dezembro, saiu a primeira venda**.

![Capa do Protocolo Programação Zero](assets/capa-curso.jpg)

O **Protocolo Programação Zero** custa **R$ 29,90** (de R$ 49,90) e hoje inclui:

- Guia completo em PDF;
- 6 áudios de estudo;
- 4 vídeos práticos (termos e linguagens, site + calculadora, jogo da cobrinha em Python, entre outros);
- Jogo de exercícios com **16 desafios** de Python, HTML, CSS e JavaScript;
- PDF de exercícios temáticos com **15 desafios**;
- Trilha de estudos de 10 dias;
- Projeto final guiado;
- **Exame final interativo de 12 missões** (detalhe abaixo);
- E um **Pack Acelerador** opcional de R$ 12,90, com 30 desafios extras, checklist de atalhos do VS Code, comandos essenciais de terminal e plano de prática de 30 dias.

A estrutura de venda foi montada peça por peça:

- **Página de vendas** própria, em estética terminal preta e verde, com o símbolo `>_` como identidade;
- **Checkout na Kiwify**, com Pix, boleto e cartão — o pagamento confirmado libera o acesso na área de membros automaticamente, sem ninguém precisar aprovar nada na mão;
- **Afiliados a 50%** de comissão;
- **Agente recuperador de vendas** da própria plataforma, treinado com as respostas sobre o curso, para chamar quem abandona o carrinho;
- **Webhook** ligando a Kiwify a um receptor na própria página, para avisar cada venda nova em até 15 minutos;
- Página de captura com lista de interessados, monitorada automaticamente.

### O exame que o aluno joga

Em vez de prova de múltipla escolha, o exame final é um jogo: **12 missões** em que o aluno digita código de verdade num terminal, com o site aparecendo ao vivo do outro lado da tela. Começa com HTML (estrutura, título, texto, imagem, link), passa por CSS (cor, fonte, espaçamento, layout) e termina com JavaScript (botão que reage ao clique, contador). Cada missão tem instrução, passos numerados e um botão de **diquinha** que custa pontos. No fim, o aluno baixa o site que ele mesmo construiu.

### A simulação de 27 missões

Depois do exame, veio o passo seguinte: peguei uma playlist de aulas de criação de site profissional (HTML, CSS, JavaScript e Bootstrap) e transformei o conteúdo numa **simulação jogável de 27 missões**. O aluno digita tudo — menu responsivo, capa, seções, cards, rodapé, animações, carrossel — e vê o site nascendo em tempo real, terminal de um lado, navegador do outro, inclusive no celular, lado a lado. As dicas só aparecem num cantinho da tela quando ele trava: a ideia é ele formular o código, não copiar a resposta.

![Simulação de 27 missões: terminal e navegador lado a lado no celular](assets/simulacao-lado-a-lado.png)

**Exemplo real, gravado da ferramenta funcionando:** [▶ assistir a um trecho da simulação em tempo real](assets/simulacao-27-missoes.mp4) — o código é digitado de um lado e o site nasce do outro, sem ilustração.

## 2. Conteúdo todo dia: a máquina de reels

Curso sem tráfego não vende. Então o Protocolo virou também uma máquina de conteúdo:

- **2 reels novos por dia**, às 10h30 e às 19h, sem data para parar — produção começando 1 hora antes de cada postagem;
- Cada reel: tema de jogo famoso ou truque testável ("o spray do CS2 não é aleatório", "a mira do Fortnite fecha quando tu para", "fechou a aba errada? ela não morreu"), narração sincronizada cena a cena, estética terminal, trilha licenciada em volume baixo e chamada para comentar **ZERO**;
- Postagem em **Instagram, Facebook, TikTok e YouTube Shorts**, com fila organizada para respeitar o teto de uploads do canal;
- E agora o formato novo: **vídeos longos horizontais de 10 a 15 minutos**, estilo documentário, contando histórias de hackers reais que foram presos — como montaram o esquema, qual foi o erro que derrubou cada um e qual a lição de programação e segurança por trás. O primeiro, sobre Albert Gonzalez, o homem que roubou mais de 170 milhões de números de cartão trabalhando como informante da polícia, já está produzido.

![Capa do primeiro vídeo longo: Albert Gonzalez](assets/capa-video-longo-albert-gonzalez.jpg)

Os números reais até aqui, sem maquiagem: no Instagram, mais de **6.900 visualizações** e 25 seguidores; no TikTok, mais de **8.200 visualizações** e 33 seguidores; no YouTube, mais de **3.500 visualizações** e 10 inscritos. E o gargalo, dito com todas as letras: **só 3 cliques no link da bio** em toda a história da conta. Alcance existe; a ponte para o clique é o próximo problema a resolver — inclusive com um plano de anúncios pagos de baixo custo já encomendado para janeiro, mirando pelo menos 15 vendas por mês, sem gastar um real sem conta fechada antes.

## 3. Sombra: O Despertar — a série de anime

Em paralelo, nasceu uma segunda frente, completamente separada do curso: **Sombra: O Despertar**, uma série de anime feita a partir das minhas fotos, com o personagem reconhecível, em estilo mangá/anime.

- Um **filme de quase 5 minutos** e uma versão de 3 minutos guardada;
- **Temporada 1 encerrada** em 22 de dezembro, com 8 episódios publicados no Instagram, TikTok e YouTube Shorts;
- Regras de produção levadas a sério: nada de distorção de imagem fingindo movimento — personagem, sombra, faca e ambiente se movendo de verdade, cada um no seu ritmo; batalhas contínuas, quadro a quadro; aparência fiel dos personagens conferida rosto por rosto contra a folha de referência;
- **Temporada 2 estreia em 1º de janeiro de 2027**, às 18h no Instagram e TikTok, Short às 21h30. O episódio 1, "A Rua Não Esquece", tem 90 segundos, todas as cenas animadas no padrão novo, legenda queimada sincronizada com a narração inteira — e já está agendado.

![Frames do episódio 1 da temporada 2, "A Rua Não Esquece", com legenda sincronizada](assets/sombra-t2-ep1-frames.jpg)

**Exemplo real:** [▶ assistir ao preview do episódio 1 da temporada 2](assets/sombra-t2-ep1-preview.mp4) — 90 segundos, todas as cenas animadas, legenda queimada sincronizada com a narração.

A frase da série resume bem o espírito: *"Ele herdou o sangue do pai. Não o destino."*

## 4. A automação por trás de tudo

Nada disso anda na mão. O sistema que opera a partir da conversa inclui:

- **Agendadores conectados por API** (Buffer e Metricool) para Shorts, TikTok e vídeos longos, com conferência de fila, teto de uploads e cota mensal antes de prometer qualquer horário;
- **Monitoramento automático** de cadastros na página, vendas e eventos de pagamento, avisando só quando tem novidade de verdade;
- **Postagem automática** de reels e stories nos horários travados, com relatório de link de cada plataforma assim que cai;
- **Regras escritas** que o sistema segue: post falhou, remarca para o dia mais próximo; nada de misturar os dois projetos; conteúdo guardado só sai com ordem; texto na tela sempre com acentuação correta e conferência visual antes de publicar.

É a parte que mais me empolga: eu decido e aprovo; o sistema produz, posta, mede e entrega.

## 5. O plano para 2027: QA → dev → IA aplicada

O objetivo maior não é só vender curso: é **trabalhar de verdade com software** — desenvolvedor, testador/QA ou algo parecido. Já estou fazendo um curso gratuito patrocinado pela AWS pela DIO, e o plano de 2027 está montado em fases, 6 a 8 horas por semana:

- **Janeiro:** fechar o bootcamp DIO/AWS, Python de verdade e Git/GitHub — publicando o exame e a simulação do Protocolo como portfólio;
- **Fevereiro/março:** QA de verdade (casos de teste, pytest, APIs REST, SQL básico) e primeiras candidaturas;
- **Abril a junho:** backend com FastAPI e Docker, e a primeira IA funcionando — um assistente com RAG respondendo sobre documentos reais, com API e testes próprios;
- **Julho a setembro:** agentes de IA, com o diferencial de saber testar o que constrói;
- **Outubro a dezembro:** certificação AWS só se fizer sentido, com projeto no ar.

Uma estrada só: cada fase serve às duas frentes ao mesmo tempo, e cada fase termina com um projeto publicado — porque um projeto no ar vale mais que três cursos assistidos.

## O que aprendi nesses 15 dias

1. **Estrutura não vende sozinha.** Página, checkout e curso prontos não geram venda sem tráfego chegando no botão de comprar.
2. **Conteúdo diário é construção, não colheita.** O primeiro mês é para erguer a base; a curva vira para quem não desiste na segunda semana.
3. **Automação boa é a que opera, não a que só vigia.** Monitorar é fácil; produzir, postar, conferir e reportar sozinho é o que muda o jogo.
4. **Número honesto vale mais que número bonito.** 3 cliques na bio doem, mas são eles que mostram onde atacar.
5. **Dá para começar do zero, de verdade.** Sem empresa, sem equipe e sem anúncio — com uma IA do lado, decisão rápida e trabalho todo dia.

Isso aqui é só o começo. Em janeiro: estreia da temporada 2, plano de anúncios, portfólio no GitHub e o primeiro passo do plano QA/dev/IA.

**Protocolo Programação Zero** — página: https://protocoloprogzero.netlify.app/ · Instagram: [@protocoloprogzero](https://www.instagram.com/protocoloprogzero/) · YouTube: [@protocoloprogzero](https://www.youtube.com/@protocoloprogzero) · TikTok: [@_protocoloprogzer](https://www.tiktok.com/@_protocoloprogzer)
**Sombra: O Despertar** — Instagram: @sombraodespertar · TikTok: sombrao.despertar
