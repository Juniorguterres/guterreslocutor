# Site Junior Guterres: guia para continuar o site com o Claude

Este guia explica como continuar criando e alterando o site do Junior Guterres com o Claude
sem desconfigurar o que já foi feito.

- **Site no ar:** https://guterreslocutor.com.br
- **Código (GitHub, conta do Junior):** https://github.com/Juniorguterres/guterreslocutor

---

## O que tem nesta pasta

| Arquivo / pasta | Para que serve |
|---|---|
| `CLAUDE.md` | **Manual para o Claude.** Tem tudo sobre o site: cores, seções, funções, regras e decisões já tomadas. O Claude lê esse arquivo sozinho quando a pasta está conectada. |
| `LEIA-ME.md` | Este guia, para você. |
| `index.html` | O site inteiro. |
| `assets/` | Foto do Junior e ícones da aba do navegador. |
| `logos/` | Logos das marcas do carrossel. |
| `_backup/` | **Backup de emergência** (veja o fim deste guia). |

---

## Como configurar no seu Claude (uma vez só)

### Opção A: pelo app do Claude, com o GitHub (recomendado)
1. No Claude, crie um **Projeto** novo, por exemplo "Site Junior Guterres".
2. Conecte o GitHub (Configurações → Conectores) e dê acesso ao repositório
   **Juniorguterres/guterreslocutor**. Se aparecer o pedido para instalar o app do Claude
   no GitHub, marque esse repositório.
3. Na primeira conversa, escreva:
   > "Abra o repositório Juniorguterres/guterreslocutor e leia o CLAUDE.md antes de qualquer alteração."
4. A partir daí, é só pedir as mudanças normalmente. O Claude altera, testa e publica.

### Opção B: pelo app do Claude no computador, com esta pasta
1. Salve esta pasta num lugar fixo do computador (ex.: `Documentos/Site Junior Guterres`).
2. No app do Claude para computador, abra uma conversa (de preferência dentro de um Projeto)
   e use **+ → Adicionar pasta** para conectar esta pasta.
3. Escreva: *"Leia o CLAUDE.md desta pasta antes de qualquer alteração."*
4. Para publicar, o Claude também vai precisar de acesso ao GitHub (Opção A). Sem esse acesso,
   ele altera os arquivos da pasta e você publica do jeito explicado mais abaixo.

### Opção C: Claude Code (terminal)
```
git clone https://github.com/Juniorguterres/guterreslocutor
cd guterreslocutor
claude
```
O Claude Code lê o `CLAUDE.md` automaticamente.

---

## Como pedir mudanças sem estragar nada

- **Seja específico:** diga *o quê* e *onde*. Exemplo: "Na seção Serviços, troque o card
  'Esperas telefônicas' por 'Audiobook'."
- **Mande print** quando for algo visual. Funciona muito bem.
- **Uma mudança por vez**, e confira no site antes de pedir a próxima.
- Se algo ficar estranho, peça: *"desfaça a última alteração"*.
- Se quiser mudar o visual inteiro (cores, fontes), diga claramente. O manual manda o Claude
  **não** mexer nisso sem pedido.

### Pedidos comuns (pode copiar)
- **Trocar WhatsApp ou e-mail:** "Troque o WhatsApp do site para (54) 9 XXXX-XXXX."
- **Nova marca no carrossel:** anexe a imagem do logo e escreva "Acrescente esta logo no carrossel de marcas."
- **Tirar uma marca:** "Remova a marca X do carrossel."
- **Trocar a foto:** anexe a foto e escreva "Troque a foto do Junior por esta, sem fundo, mantendo o microfone atrás."
- **Novo trabalho de áudio:** basta publicar como **público** no SoundCloud do Junior. Aparece sozinho no site.

---

## Publicar sem o Claude ter acesso ao GitHub

1. Entre em https://github.com/Juniorguterres/guterreslocutor
2. Clique em **Add file → Upload files**.
3. Arraste os arquivos alterados (ex.: `index.html`, ou o logo novo **dentro da pasta `logos`**).
   Mantenha a mesma estrutura de pastas.
4. Clique em **Commit changes**. Em 1 ou 2 minutos o site atualiza.
   Se aparecer a versão antiga, recarregue com **Ctrl+Shift+R** (Mac: Cmd+Shift+R).

---

## Últimas alterações

- **05/12/2026:** o player do SoundCloud ficou mais estreito, com espaço nas laterais, e a janela
  roxa em volta dele foi ajustada ao player (mais estreita e com o mesmo espaço em todos os lados).
  A faixa de palavras rolando (entre Serviços e Como Funciona) ficou cerca de 35% menor.
  Os detalhes técnicos estão no `CLAUDE.md`.

---

## Backup de emergência

O site está guardado de três formas:

1. **Pasta `_backup/`** (nesta pasta): tem o arquivo `site-junior-guterres-2026-12-05.zip` com
   o site completo e as instruções `COMO-RESTAURAR.md`.
2. **No GitHub, uma cópia congelada da versão final:** branch `backup-2026-12-05`. Para baixar:
   https://github.com/Juniorguterres/guterreslocutor/archive/refs/heads/backup-2026-12-05.zip
   (não edite essa branch; ela é só para guardar)
3. **Histórico do GitHub:** toda alteração fica registrada e pode ser desfeita.

Se algo quebrar, peça ao Claude: *"Restaure o site para o backup backup-2026-12-05."*
Ou siga o `_backup/COMO-RESTAURAR.md` para fazer sem o Claude.
