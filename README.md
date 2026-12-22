# Cartas de anuência — UFERSA

Modelos editáveis de cartas de anuência da Universidade Federal Rural do Semi-Árido (UFERSA). O repositório oferece duas alternativas independentes, para situações distintas: uma carta institucional em LaTeX e uma carta de anuência de orientador(a) para entrega da versão final de TCC em HTML.

## Arquivos

| Arquivo | Finalidade |
| --- | --- |
| `carta_anuencia.tex` | Carta institucional relacionada à Mobilidade Acadêmica Interna, pronta para personalização e geração em PDF. |
| `carta_anuencia.html` | Carta de anuência de orientador(a) para entrega da versão final de TCC ao Sistema de Bibliotecas da UFERSA. Pode ser preenchida no navegador e impressa em PDF. |
| `eps_brasao_ufersa.eps` | Brasão utilizado no cabeçalho do modelo LaTeX. |
| `eps_brasao_ufersa.png` | Versão do brasão compatível com navegadores, usada no cabeçalho do modelo HTML. |

## Modelo HTML — anuência para TCC

1. Abra `carta_anuencia.html` em um navegador.
2. Preencha os campos exibidos no início da página. O texto da carta é atualizado automaticamente.
3. Selecione **Exportar para PDF** e, na janela de impressão, escolha **Salvar como PDF** (ou imprima normalmente).

Os campos de preenchimento não aparecem na impressão. Revise nomes, título, data de defesa e local antes de exportar.

## Modelo LaTeX — mobilidade acadêmica

Edite `carta_anuencia.tex`, em especial os comandos identificados como “Dados editáveis” e o parágrafo principal da carta. O arquivo já contém dados de exemplo, que devem ser substituídos antes do uso.

Como o brasão está no formato EPS, uma forma compatível de gerar o PDF é usar a cadeia DVI/PostScript:

```bash
latex carta_anuencia.tex
dvips carta_anuencia.dvi
ps2pdf carta_anuencia.ps carta_anuencia.pdf
```

Também é possível converter previamente `eps_brasao_ufersa.eps` para PDF e então compilar com `pdflatex`.

## Requisitos

- Para o modelo HTML: um navegador moderno com suporte a impressão.
- Para o modelo LaTeX: uma distribuição LaTeX (como TeX Live ou MiKTeX) e, para o fluxo acima, `dvips` e Ghostscript (`ps2pdf`).

## Licença

Livre para uso e adaptação. Verifique e mantenha as informações institucionais aplicáveis ao documento que for emitir.
