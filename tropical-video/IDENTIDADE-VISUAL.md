# Tropical Implantes: identidade visual para vídeos

Anotações tiradas do site `www.tropicalimplantes.com.br` (pasta `site/`) e dos vídeos já feitos (pasta `tropical-video/`). Serve para você colar num prompt e pedir novos vídeos com a mesma cara.

## 1. Quem é e como fala

- Clínica odontológica em Santa Cruz do Sul/RS. Foco em implantes e reabilitação oral, com estética, ortodontia, endodontia, cirurgia, dentística e prótese.
- Frase da marca: "Seu sorriso é a nossa maior conquista."
- Promessas de atendimento: humanizado, planejamento digital, equipe especializada, biossegurança, "sem pressa e sem surpresas".
- Tom: calmo, acolhedor e claro. Frases curtas, sem gíria, sem exagero.
- Público dos vídeos: adultos, principalmente quem perdeu dente depois dos 50.

## 2. Cores

| Papel | Nome | Hex |
|---|---|---|
| Fundo escuro principal | Verde 900 | `#1F2E23` |
| Fundo mais escuro | Verde 950 | `#16211A` |
| Verde da marca | Verde 700 | `#4A6B53` |
| Verde de destaque | Verde 600 | `#588157` |
| Verde escuro de apoio | Verde 800 | `#3A5A40` |
| Verde sálvia | Sálvia 400 | `#A5BA95` |
| Verde sálvia claro | Sálvia 300 | `#C0CFB2` |
| Fundo claro de apoio | Sálvia 100 / 200 | `#F1F4EB` / `#E9EDDF` |
| Fundo claro principal e dente | Creme | `#FAF9F6` |
| Destaque (letreiro da fachada) | Dourado | `#C8A55A` |
| Dourado claro | Dourado 200 | `#E6CF98` |
| Marrom terroso | Argila | `#543323` |
| Texto secundário | Verde acinzentado | `#4B6353` |

Regras de uso:
- Fundos de abertura e de preocupação: verdes escuros (`#16211A` a `#1F2E23`), com um brilho verde `#588157` num canto e um toque marrom `#543323` no canto oposto.
- Fundos de alívio e solução: creme (`#FAF9F6`) para sálvia (`#E9EDDF`).
- Dourado só para destaque: palavra-chave do título, botão, selo, linha sublinhada. Nunca como fundo grande.
- Texto sobre fundo claro: `#1F2E23` ou `#4A6B53`. Nunca verde claro ou dourado sobre claro (falha de contraste).
- Texto sobre fundo escuro: `#FAF9F6`, com a palavra de destaque em `#C8A55A`.
- Sem azul, vermelho, rosa ou neon. O vermelho só aparece como a gengiva nas ilustrações (`#C27B6B`).

## 3. Fontes

- Títulos: **Playfair Display**, peso 700, espaçamento entre letras levemente negativo (`-0.02em`). No site também aparece **Lora** nos títulos de seção, mas ela não existe no HyperFrames, então nos vídeos use Playfair.
- Texto e rótulos: **Montserrat**, pesos 500 a 700.
- Rótulos pequenos em maiúsculas, com espaço entre as letras (`0.12em` a `0.22em`).
- Nos vídeos verticais: títulos de 100 a 112 px, subtítulos de 44 px, nada abaixo de 28 px.

## 4. Marca e imagens

- Símbolo do site: um dente branco (`#FAF9F6`) dentro de um círculo verde-escuro com borda dourada, com uma linha dourada ondulada como um rio embaixo do dente. É um marcador simples, não o logo oficial.
- O logo oficial da clínica (o da placa da fachada) não está nos arquivos. Quando tiver o arquivo, use-o como está, sem redesenhar.
- Foto real: a fachada da clínica (`tropical-video/assets/fachada.jpg`). Mostrar dentro de um arco (cantos de cima totalmente arredondados), borda dourada de 6 px.
- Ilustrações são desenhadas em SVG, com traço limpo, sem sombra pesada: dente creme, osso bege (`#E9DCC8`), gengiva `#C27B6B`, implante em cinza metálico com rosca.
- Não usar fotos de banco de imagens genéricas nem rostos inventados.

## 5. Formas e efeitos

- Cantos arredondados grandes: 14, 20 e 28 px nos cartões, e 999 px nos botões e etiquetas.
- Cartões claros com borda fina `rgba(88,129,87,.32)` e sombra suave verde-escura (`0 22px 70px rgba(31,46,35,.08)`).
- Efeito de vidro (desfoque do fundo) só em chips e cartões flutuantes sobre fundo escuro.
- Botão principal: pílula dourada com texto `#16211A`, com um anel de luz que pulsa.

## 6. Clima e movimento

A atmosfera é úmida e tropical, sem estereótipo (sem arara, tucano ou selva desenhada). O repertório aprovado:

- **Encontro das águas:** linhas onduladas em dois tons (verde sálvia e dourado/argila) correndo lado a lado sem se misturar.
- **Linhas de rio** pontilhadas passando devagar no fundo.
- **Névoa úmida:** manchas de luz desfocadas flutuando.
- **Sombra de folhas** balançando bem de leve, quase imperceptível.
- **Chuva da tarde** em faixas finas, só como transição ou fundo de chamada.
- Movimento: entradas suaves (curva `cubic-bezier(.22,1,.36,1)`), texto subindo 20 a 40 px, sublinhado dourado que se desenha, selo girando devagar. Um único efeito forte por cena.
- Ritmo: nova informação a cada 2 a 4 s, tempo para ler (cerca de 0,5 s mais 0,3 s por palavra).

## 7. Estrutura que funcionou no vídeo de implante (16 s)

1. Gancho (0 a 3,4 s): pergunta ou situação, título já visível no primeiro quadro.
2. Preocupação (3,4 a 7,6 s): o que acontece sem tratamento, mostrado com ilustração.
3. Solução (7,6 a 11,8 s): fundo claro, a explicação do tratamento.
4. Chamada (11,8 a 16 s): foto da fachada, botão "Agendar avaliação", WhatsApp, cidade, marca e responsável técnico.

## 8. Regras de conteúdo (publicidade odontológica)

- Nada de "o melhor", "garantido", "sem dor", promessa de resultado ou comparação com outras clínicas.
- Antes e depois só com autorização escrita do paciente.
- Não inventar percentuais, preços, prazos nem números. Só usar números que a clínica confirmou.
- Os depoimentos (Marina Carvalho, Rafael Souza, Juliana Prado) e os números "2.000+ implantes" e "nota 4,9" vieram do site antigo e parecem texto de exemplo. Não usar em vídeo até a clínica confirmar.
- A preocupação vem de fato conhecido (perda de osso, dentes vizinhos se movendo), sem assustar com exagero.
- Rodapé da chamada: "Resp. técnico: Valdey Feitoza · CRO-RS 33290".

## 9. Dados de contato

- Endereço: Rua Marechal Floriano, 931, anexo 1, Centro, Santa Cruz do Sul/RS
- WhatsApp: (51) 98081-7777 (o site antigo mostrava (51) 98081-07777, com um dígito a mais; confirmar com a clínica)
- E-mail: contato@tropicalimplantes.com.br
- Horário: segunda a sexta, 8h às 19h; sábado, 8h às 15h
- Site: https://www.tropicalimplantes.com.br

## 10. Formato dos vídeos

- Stories e Reels: 1080 x 1920, 30 fps, de 12 a 16 s.
- Nada importante nos 250 px de cima nem abaixo de 1580 px (a interface do Instagram cobre).
- O primeiro quadro é a capa: título ou imagem já visíveis em 0 s, nunca tela preta nem logo sozinho.
- Uma ideia por cena. Sem áudio por enquanto. Para música, a clínica envia o MP3 (o catálogo grátis do HyperFrames não funciona neste ambiente e a geração de música é um recurso pago).

## 11. Regras técnicas do HyperFrames

- Antes de criar cenas, ler a skill `hyperframes` e rodar `npx hyperframes check --json` e `npx hyperframes snapshot --at <segundos>` depois de cada mudança.
- Cada cena é um arquivo em `compositions/`, com tudo dentro de `<template>`, raiz com `#root` e timeline registrada em `window.__timelines["<id>"]`.
- Dentro das cenas usar `fromTo`, nunca `from`. Não usar `Date.now()`, `Math.random()` nem `repeat: -1`.
- Não pôr `transform` em CSS num elemento que o GSAP anima.
- Fontes embutidas no HyperFrames: Playfair Display e Montserrat. Lora não está.
- Mostrar os quadros e esperar a aprovação antes de renderizar o MP4: `npx hyperframes render -q delivery -o final/<nome>.mp4`.
- Para o vídeo ser um loop, o último quadro precisa ser igual ao primeiro.

## 12. Prompt pronto para copiar

```
Crie um vídeo vertical para Instagram (stories e Reels) da clínica odontológica
Tropical Implantes, de Santa Cruz do Sul/RS, usando HyperFrames.

TEMA: [escreva aqui, por exemplo: "Clareamento dental: o que esperar da avaliação"]
PÚBLICO: [por exemplo: adultos de 30 a 55 anos]
DURAÇÃO: [por exemplo: 15 s]
TEXTO QUE DEVE APARECER: [frases exatas, se houver]

IDENTIDADE VISUAL
- Cores: fundo escuro #16211A e #1F2E23; verde da marca #4A6B53 e #588157; sálvia
  #A5BA95 e #C0CFB2; creme #FAF9F6 (fundos claros e dente); dourado #C8A55A só para
  destaques; marrom #543323 como toque. Sem azul, vermelho, rosa ou neon.
- Fontes: títulos em Playfair Display 700 (100 a 112 px); texto em Montserrat
  500 a 700; nada abaixo de 28 px.
- Cantos bem arredondados, botões em pílula dourada, cartões claros com sombra
  verde suave.
- Clima: úmido e tropical, sem estereótipo. Use linhas de água em dois tons
  (sálvia e dourado) correndo lado a lado, névoa desfocada e uma sombra de folhas
  bem leve. Nada de arara, tucano ou selva desenhada.
- Imagens: ilustrações em SVG, limpas. A única foto real é a fachada da clínica,
  em arco com borda dourada. Não use fotos de banco de imagens.
- Movimento: entradas suaves, texto subindo, sublinhado dourado que se desenha,
  um efeito forte por cena. Nova informação a cada 2 a 4 s.

FORMATO
- 1080x1920, 30 fps. Nada importante nos 250 px de cima nem abaixo de 1580 px.
- O primeiro quadro já mostra título ou imagem (é a capa). Sem áudio.
- Estrutura: gancho, preocupação ou contexto, solução, chamada.
- Chamada final: botão "Agendar avaliação", WhatsApp (51) 98081-7777, Santa Cruz do
  Sul/RS, e "Resp. técnico: Valdey Feitoza · CRO-RS 33290".

REGRAS DE CONTEÚDO
- Publicidade odontológica: sem "o melhor", "garantido" ou promessa de resultado.
  Sem antes e depois. Sem inventar números, preços, prazos ou percentuais.
- Não use depoimentos nem números de pacientes.

ENTREGA
- Rode npx hyperframes check --json e snapshot, mostre os quadros e espere a
  minha aprovação antes de renderizar o MP4.
```

## 13. Para confirmar com a clínica

- O telefone correto do WhatsApp.
- O logo oficial em arquivo (SVG ou PNG com fundo transparente).
- Se os depoimentos e os números do site são reais.
- Se podem usar fotos reais da equipe, do consultório e de pacientes (com autorização).
