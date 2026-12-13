# Histórico de alterações

Cada versão aponta para o commit em que foi publicada. Para voltar a uma versão anterior, veja "Como reverter" no fim deste arquivo.

## v1.1 (13/12/2026): Tabela de preços, fotos e vídeos novos
Commit `dd2eed0`.

**Site completo (`site/index.html`)**
- Nova seção **Tabela de preços** (`#catalogo`), com abas por categoria: Sofás; Cadeiras, poltronas e puffs; Colchões e quarto; Automotivo; Aeronaves.
- Cada item mostra a faixa de preço (mínimo a máximo) e tem botões + e − para marcar a quantidade.
- Barra fixa mostra quantos itens foram marcados e a estimativa total (soma dos mínimos e dos máximos).
- Fotos e vídeos ligados aos preços: sofá retrátil, cadeiras e puff com vídeo; colchões com comparador antes/depois; botão "Ver foto" nos itens que têm foto.
- O formulário de orçamento agora usa os itens marcados na tabela e envia a estimativa no texto do WhatsApp (substitui a lista fixa de itens da v1.0).
- Mosaico do topo trocado por fotos reais enviadas pela empresa.
- Galeria: 4 fotos novas no início.
- Seção de vídeos: os vídeos do Instagram (que precisavam do player do Instagram) foram trocados por 4 vídeos próprios, que tocam no próprio site.
- Menu ganhou o link "Preços" e o botão do topo virou "Ver tabela de preços".

**Link na bio (`index.html`)**
- Novo card "Tabela de preços", que abre o site direto na seção de preços.

**Arquivos novos**
- `assets/img/catalogo/`: 8 fotos enviadas pela empresa (convertidas para WebP).
- `assets/video/`: 7 vídeos comprimidos (MP4, sem áudio) e a capa de cada um (WebP).

## v1.0 (08/12/2026): Primeira versão
Commit `169b1a6`.
- `index.html`: link na bio com cards para o WhatsApp, card para o site e galeria.
- `site/index.html`: site completo com serviços, galeria, vídeos do Instagram, passo a passo, depoimentos, dúvidas e formulário de orçamento.

## Como reverter
- Ver os arquivos de uma versão no GitHub: abra `https://github.com/gusttavoteles/cleanestofados/tree/169b1a6` (troque pelo commit da versão).
- Desfazer a v1.1 com segurança, mantendo o histórico: `git revert dd2eed0` e depois `git push`.
- Ver exatamente o que mudou: `https://github.com/gusttavoteles/cleanestofados/compare/169b1a6...dd2eed0`.
