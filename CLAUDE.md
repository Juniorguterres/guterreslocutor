# CLAUDE.md: Site Junior Guterres | Locutor Profissional

Leia este arquivo inteiro antes de qualquer alteração. Ele é o manual de continuidade do site:
o que existe, como está montado, quais decisões já foram tomadas com o cliente e o que **não**
pode ser quebrado. Responda ao usuário sempre em **português do Brasil**.

---

## 1. Visão geral

- **O que é:** site de uma página (one-page) do locutor profissional **Junior Guterres**.
- **Tecnologia:** HTML + CSS + JavaScript puros, **um único arquivo `index.html`**, sem framework,
  sem build, sem npm. Não introduza React, Tailwind, bundlers, jQuery etc.
- **Hospedagem:** GitHub Pages.
  - **Repositório oficial:** https://github.com/Juniorguterres/guterreslocutor (conta do Junior; branch `main`, pasta raiz `/`)
  - **Domínio:** https://guterreslocutor.com.br (arquivo `CNAME` na raiz; **não apague**)
  - Endereço GitHub de reserva: https://juniorguterres.github.io/guterreslocutor/ (redireciona para o domínio)
  - Cada `push` na `main` publica sozinho em 1 ou 2 minutos.
  - O repositório `lucasfortesrec-lgtm/locutorguterres` foi onde o site foi desenvolvido; é só
    histórico/cópia. Faça as alterações no repositório oficial do Junior.
- **Dependências externas (únicas):** Google Fonts (Archivo, Instrument Serif, JetBrains Mono)
  e o player do SoundCloud (iframe). Todos os logos e imagens ficam **dentro** do repositório.
  Não volte a fazer hotlink de imagens de outros sites.

## 2. Estrutura de arquivos

```
index.html          ← o site inteiro (CSS no <style>, JS no <script> no fim)
assets/
  junior.webp       ← foto do Junior sem fundo (832×1150), usada na seção Sobre
  favicon.svg       ← favicon "JG" (círculo escuro, contorno laranja)
  favicon-32.png    ← favicon PNG de reserva
  apple-touch-icon.png ← ícone 180×180 para "adicionar à tela inicial"
logos/              ← logos das marcas do carrossel (PNG/SVG com fundo transparente)
CLAUDE.md           ← este manual (para o Claude)
LEIA-ME.md          ← guia para a pessoa (humano)
README.md           ← descrição curta do repositório
CNAME               ← domínio guterreslocutor.com.br (GitHub Pages)
```

Se você recebeu isto como **pasta** (pacote), a pasta `_backup/` contém o backup de emergência.
Ela **não** vai para o GitHub (está no `.gitignore`).

## 3. Identidade visual (não mude sem o usuário pedir)

Variáveis CSS no topo do `<style>`:

| Variável | Valor | Uso |
|---|---|---|
| `--bg` | `#0e0a12` | fundo geral (preto arroxeado) |
| `--ink` | `#f3eee6` | texto principal (creme) |
| `--mute` | `#9a938b` | texto secundário |
| `--red` | `#e18b34` | **laranja da marca**: botões, destaques, palavras em itálico, contornos |
| `--amber` | `var(--red)` | palavras em itálico dos títulos (são laranjas, **não roxas**) |
| `--purple` | `#65287a` | **roxo da marca**: só em fundo, brilhos, ondas, barras, seleção de texto |
| `--lilac` | `#b07fd1` | roxo claro: ondas do fundo e contorno dos cards de serviço no hover |
| `--gold` | `#e8ab3e` | detalhes pequenos (eyebrow "LOCUTOR PROFISSIONAL", medidores do player) |

Regras já combinadas com o cliente:
- **Textos de destaque são laranja `#E18B34`**, nunca roxos. O roxo é só ambiente/fundo.
- Os nomes das variáveis (`--red`, `--amber`) são históricos; o valor é o que vale. Não renomeie.
- Tipografia: títulos em **Archivo** (largo, caixa alta, pesado); palavras de ênfase em
  **Instrument Serif itálico**; rótulos e números em **JetBrains Mono** com espaçamento largo.
- Paleta de origem: banner do Junior (laranja + roxo). Não introduza outras cores de destaque.

## 4. Seções (ordem atual)

| # | id | Conteúdo |
|---|---|---|
| (topo) | `#inicio` | Hero "A VOZ QUE SUA MARCA *precisa.*", botões, relógio "● REC" |
| 01 | `#marcas` | Carrossel de marcas "QUEM JÁ *confiou.*" (2 faixas) |
| 02 | `#sobre` | "CADA PALAVRA / *no tom certo.*" + foto do Junior com microfone atrás |
| 03 | `#trabalhos` | Player do SoundCloud "ao vivo" |
| 04 | `#servicos` | 6 cards de serviço (grid 3×2) |
| (faixa) | marquee | faixa de palavras rolando (Spot de rádio, Locução em off…) |
| 05 | `#processo` | Como funciona: Briefing, Gravação, Entrega |
| 06 | `#contato` | "VAMOS *gravar?*", WhatsApp, e-mail (card), linha de contato |
| rodapé | footer | © ano, Instagram, SoundCloud, Topo |

Menu do topo: Início, Marcas, Sobre, Trabalhos, Serviços, Contato + botões **ON AIR** e **INSTAGRAM**.
Se mudar a ordem das seções, **renumere** os rótulos `<b>01</b>`… e reordene o menu.

## 5. Onde editar conteúdo: o bloco `CONFIG`

No `<script>`, logo no início, existe `const CONFIG = {...}`. **Conteúdo editável fica ali**:

- `whatsapp`: só dígitos com DDI+DDD (`5554984012346` = (54) 9 8401-2346)
- `whatsappMsg`: mensagem pronta que abre no WhatsApp
- `instagram`: `https://www.instagram.com/juniorguterresvoz/`
- `email`: `guterreslocutor@gmail.com`
- `brands`: lista do carrossel (ver seção 7)
- `services`: lista de `[título, descrição]` (manter **6** itens para o grid 3×2 fechar)
- `marquee`: palavras da faixa rolante

Atenção: o número de WhatsApp e o e-mail **também** aparecem escritos à mão na linha
`.contact-info` da seção Contato. Ao trocar, atualize os dois lugares.

## 6. Funcionalidades: como funcionam e o que não quebrar

**Fundo animado (canvas `#waves`)**: ondas sonoras em camadas (laranja, lilás, dourado, roxo)
+ barras de espectro na base. No desktop reagem à posição do mouse e à velocidade de rolagem.
Respeita `prefers-reduced-motion`.

**Cursor personalizado (só desktop com mouse)**: `.cursor` + `.cursor-dot`, `z-index:1000`.
Precisa ficar **acima de tudo** (inclusive do card de e-mail, `z-index:200`). Se criar qualquer
camada nova (modal, overlay), mantenha o z-index dela **abaixo de 1000**.

**Header fixo**: `z-index:50`. O `main` tem `z-index:2`. Se o header ficar abaixo do conteúdo,
os links do menu param de funcionar (já aconteceu, não repita).

**Menu mobile**: abre em tela cheia. Ao abrir, o header recebe `.menu-open`, que **remove o
`backdrop-filter`**. Isso é obrigatório: com `backdrop-filter` o menu `position:fixed` fica preso
dentro do header e some depois de rolar a página.

**Carrossel de marcas (`dragCarousel`)**: implementado em JS (não é animação CSS).
- Rola sozinho; começa no sentido de leitura (para a esquerda).
- Arrastável com mouse, dedo e trackpad (gesto lateral).
- **Depois de empurrar/puxar, continua rolando sozinho para o lado em que foi empurrado** (`dir`).
  A troca de sentido é suave (`autoV`).
- **Limite de velocidade do arremesso: `MAXV = 6`** px/quadro. O freio é `0.95`. O cliente pediu
  exatamente isso. Não aumente o limite e não mude o ritmo automático (`.55` e `.38`).
- Os itens são duplicados (`[...row, ...row]`) para loop infinito.
- `.carousel` tem `padding:12px 0 26px` para o card **não ser cortado** ao subir no hover.

**Cards de marca**: estado normal = card escuro + logo **branco** (`filter:brightness(0) invert(1)`).
**Só no hover**: contorno laranja, fundo creme `#f6f2ec`, logo **colorido**. Marcas com `solid:true`
(Itaú, Heinz, Tramontina, Claro, Case IH, Jeep) usam cinza no estado normal porque a silhueta
branca viraria um bloco. No mobile o card tem 176×96 e nada pode passar da borda.

**Player SoundCloud "ao vivo"**: o iframe aponta para o **perfil** `soundcloud.com/lc-junior-locutor`,
não para faixas fixas. Faixas novas e públicas aparecem sozinhas. **Nunca** troque por uma playlist
ou lista fixa de faixas. Cor do player: `color=%23e18b34`.
- **Tamanho e respiro (05/12/2026, pedido do cliente):** o card roxo `.console` tem `max-width:1080px`
  e fica centralizado. Uma variável `--pad` controla o espaço interno: **32px** no desktop e **16px**
  no celular. O iframe usa `width:calc(100% - var(--pad)*2)`, `margin:var(--pad) auto` e
  `border-radius:12px`; a barra de cima (`.console-bar`) e o rodapé (`.console-foot`) usam o mesmo
  `--pad` nas laterais, para tudo ficar alinhado com as bordas do player. Não volte o player para
  largura total nem o card para a largura da seção. Para ajustar o respiro, mude só o `--pad`.
  Altura do player: 520px (desktop) / 450px (celular).

**Faixa de palavras (`.marquee`)**: reduzida a pedido do cliente (05/12/2026). Valores atuais:
`padding:16px 0`; palavras em `clamp(20px,2.6vw,36px)` e as em itálico vazado em
`clamp(23px,3vw,42px)`; `gap:36px`; `padding:0 18px`; bolinha laranja de 10px. Altura da faixa:
~82px no desktop e ~60px no celular. Não volte a aumentar. Velocidade (`38s`) mantida.

**Card de e-mail**: tudo com a classe `.mailLink` abre o card `#mailModal`, que **copia o e-mail
automaticamente** (Clipboard API com fallback `execCommand`) e mostra "✓ E-MAIL COPIADO". Tem os
botões Copiar novamente, Abrir no Gmail e App de e-mail. Fecha no ×, clicando fora ou com Esc.

**Foto do Junior (Sobre)**: `assets/junior.webp` (fundo removido) na frente; o SVG com o microfone
laranja inclinado, os anéis pulsando e o brilho roxo fica **atrás**. Parallax leve com o mouse
(foto e microfone em direções opostas). Base da foto com máscara de degradê.

**Animações de entrada**: elementos com `.reveal` aparecem ao rolar (IntersectionObserver).

**Botões magnéticos**: `.magnetic` acompanham o mouse no desktop.

## 7. Como adicionar ou trocar uma marca no carrossel

1. Deixe o logo com **fundo transparente** e recortado justo (sem margem). Salve em `logos/`
   como `nome-da-marca.png` (ou `.svg`). Largura até ~600 px, altura até ~240 px.
   - Fundo branco/liso: remova com "color to alpha" ou flood-fill a partir das bordas.
     Fundo quadriculado "falso" (imagem de site de PNG grátis) é **pixel de verdade**: precisa
     remover, inclusive dentro de letras como "e" e "p".
   - Se o logo tiver partes brancas importantes (ex.: letras brancas com contorno), use `solid:true`.
2. Adicione no `CONFIG.brands`: `{name:"Nome", logo:"logos/arquivo.png"}`
   - `icon:true` → para símbolos quadrados sem nome escrito (mostra símbolo + nome em texto).
   - `solid:true` → logo cinza no estado normal em vez de silhueta branca.
3. A distribuição nas 2 faixas é automática (itens pares em cima, ímpares embaixo).
4. **Regra do cliente: só entram marcas com logo.** Não coloque marca só com o nome.
5. Confira o hover (logo colorido legível no fundo creme) e o mobile (não pode vazar do card).

## 8. Fluxo de trabalho obrigatório

1. **Antes de mexer**, leia o trecho que vai alterar. Mudanças pequenas e cirúrgicas.
   Não reescreva o arquivo inteiro e não "reorganize" código que funciona.
2. **Não mude** cores, fontes, espaçamentos, animações ou comportamentos que o usuário não pediu.
3. **Teste** em duas larguras: desktop **1440×900** e celular **390×844** (Playwright ou navegador):
   - nenhum erro no console;
   - menu do topo leva a cada seção (desktop e mobile, inclusive depois de rolar);
   - carrossel rola, arrasta, respeita o limite e segue o sentido do empurrão;
   - card de e-mail abre, copia e fecha; cursor visível sobre ele;
   - nada estoura a largura no celular.
4. **Publique**: commit com mensagem em português descrevendo a mudança, `git push` na `main`.
   Avise o usuário que entra no ar em 1 ou 2 minutos (Ctrl+Shift+R se aparecer versão antiga).
5. Imagens novas grandes: converta para `.webp` (qualidade ~85–88) para o site continuar leve.
   Se trocar `assets/junior.webp`, mude o `?v=` no `src` para furar o cache.

Se você **não** tiver acesso de escrita ao GitHub nesta sessão: faça as alterações nos arquivos da
pasta e explique ao usuário como subir pelo site do GitHub (veja o `LEIA-ME.md`, item "Publicar
sem o Claude ter acesso ao GitHub").

## 9. Decisões já tomadas (histórico)

- Paleta: começou com o laranja do SoundCloud e mudou para laranja `#E18B34` + roxo `#65287A`
  do banner do Junior. Textos em destaque: laranja.
- Carrossel de marcas fica **logo depois do topo**; a faixa de palavras fica entre Serviços e Processo.
- Hover das marcas: colorido **só** no hover.
- Espaçamento entre seções reduzido (80 px desktop / 56 px mobile). Não volte a aumentar.
- Título do Sobre: "CADA PALAVRA" e, na linha de baixo, "*no tom certo.*" (o "no" junto de "tom").
- Instagram: **@juniorguterresvoz** (o perfil @guterres.jr é antigo, não use).
- Textos do Sobre e dos serviços vieram da bio do Junior no SoundCloud. Não invente números,
  anos de carreira, prêmios ou depoimentos.
- Domínio oficial: **guterreslocutor.com.br**, apontado para o GitHub Pages do repositório do Junior.
- 05/12/2026: player do SoundCloud mais estreito, com respiro nas laterais, e card roxo ajustado ao
  player (máx. 1080px, espaço interno uniforme). Faixa de palavras rolando ~35% menor.

## 10. Backup e restauração

- Backup no GitHub: branch **`backup-2026-12-05`** (versão finalizada). **Nunca faça commits nessa branch.**
  Restaurar só o site: `git fetch origin backup-2026-12-05` → `git checkout origin/backup-2026-12-05 -- index.html assets logos` → commit + push na `main`.
- Backup em arquivo: `_backup/` no pacote entregue (zip com o site completo + instruções).
- Antes de uma mudança grande, crie um novo ponto de backup: `git push origin main:refs/heads/backup-AAAA-MM-DD`.
