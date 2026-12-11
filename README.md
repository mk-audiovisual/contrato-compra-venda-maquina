# Contrato de Compra e Venda de Máquina — MA Viana

Gerador de contrato de compra e venda de máquina em PDF (A4), migrado da conta
antiga do GitHub (`ClaudinhoMaceio/CONTRATO-DE-COMPRA-E-VENDA-DE-MAQUINA-`)
para a conta `mk-audiovisual`, no mesmo padrão dos outros sistemas da MA Viana.

- **Site (após publicar):** https://mk-audiovisual.github.io/contrato-compra-venda-maquina/
- **Código na Central:** `contrato-compra-venda-maquina`
- **Desenvolvido por Claudinho Maceió** (crédito no rodapé com proteção)

## O que o sistema faz

- Painel de edição com todos os campos do contrato (vendedor, comprador,
  objeto/máquina, valor e valor por extenso, datas, dados bancários, multa,
  prazo de retirada, foro e nomes/documentos para assinatura).
- Prévia ao vivo do contrato completo (9 cláusulas, assinaturas e testemunhas),
  atualizada a cada digitação.
- Logo opcional no cabeçalho do contrato.
- **Gerar PDF** A4 pronto para imprimir/assinar (html2pdf via CDN — precisa de
  internet na primeira vez; depois fica no cache do aparelho).
- **Limpar Todos os Campos** para começar um contrato novo.
- Instalável como aplicativo (PWA), com botão "Instalar aplicativo" quando o
  aparelho oferece.

## Dados

**Sem dados persistentes** — igual ao sistema original: nada é salvo no
aparelho nem no banco; o documento é gerado na hora. Por isso **não há tabela
nova no Supabase** para este sistema. Os campos nascem preenchidos com o
contrato de exemplo que já vinha no sistema antigo; é só editar por cima.

## Central de Uso MK

- **Rastreador de uso** (`uso_mk`): registra abertura e geração de PDF.
- **Trava de login**: pede login só se existir login ativo para
  `contrato-compra-venda-maquina` na Central (sem login ativo, abre direto —
  trava dormente, igual aos outros filhos). Sessão de 12 horas guardando o
  login; 5 tentativas erradas bloqueiam por 15 minutos; **"Esqueci a senha"**
  grava solicitação para aprovação na Central. Administrador mestre
  (`admin=true` na Central ou login `claudinho`) entra em qualquer sistema.
  Se o sistema for travado na Central, mostra a tela "Sistema travado".

## Arquivos para publicar

`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`,
`icon-1024.png`, `icon-maskable-512.png` (e este README, se quiser).
**Não publicar** `teste-contrato.js` (harness de validação).

## Validação

- `node --check` OK nos 4 blocos de script e no `sw.js`.
- Harness funcional (`teste-contrato.js`, jsdom + fetch mockado): **24/24 PASS**
  — prévia preenchida, edição ao vivo, PDF A4, limpar campos, crédito com
  proteção, trava dormente, login certo/errado, administrador mestre,
  "Esqueci a senha" e sistema travado.
  Rodar: `NODE_PATH=/tmp/harness-admin/node_modules node teste-contrato.js`
