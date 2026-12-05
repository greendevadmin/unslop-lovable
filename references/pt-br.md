# Portuguese (Brazil)

Rules for screens in Brazilian Portuguese. Read this before the passes when the screen is in Portuguese. Portuguese is written in the Latin alphabet, so the type, spacing and color passes hold as they are. What changes is the copy, the number formats and the length of the text.

Most Portuguese slop is an English screen with the words swapped: hype that was translated word for word, a greeting with an emoji, and a mix of ways to address the reader.

## Setup

- `<html lang="pt-BR">` in `index.html`. Without it the browser picks the wrong hyphenation, spell check and number formats.
- Use a font family that includes the Latin accents and `ç`. Every family in [tokens.md](tokens.md) does, but check that the font subset the page loads is not limited to basic ASCII.
- Portuguese text runs 20 to 30% longer than English. Check that buttons, navigation rows, tabs and table headers still fit, and shorten the word before shrinking the type.

## Numbers, money and dates

- Format with `Intl.NumberFormat("pt-BR")` and `Intl.DateTimeFormat("pt-BR")` instead of building strings by hand. The decimal separator is a comma and the thousands separator a dot.
- Money: `new Intl.NumberFormat("pt-BR", { style: "currency", currency: "BRL" })` gives `R$ 48.210,00`. Pick whether cents show and keep it on the whole screen. If one figure is `R$ 48.210`, the next is not `R$ 124.860,40`.
- Percent changes: `+12% vs. mês anterior`, `3 a menos que no mês anterior`. A change always says what it compares to.
- Dates are day, month, year, like `05/12/2026`, or written out like `5 de dezembro de 2026`. Month and weekday names are lowercase inside a sentence and capitalized only at the start of a title.
- Numbers keep `tabular-nums` and align to the end of their column.

## Copy

- Sentence case, not title case. `Resumo do mês`, not `Resumo Do Mês`. Only the first word and proper nouns take a capital.
- Greeting headlines go. `Bem-vindo de volta, João! 👋` and `Olá, João!` become the page name or the period, like `Outubro de 2026`.
- No exclamation marks, and no trailing period on labels, buttons and titles.
- Hype words count as hype: revolucione, turbine, potencialize, transforme, destrave, desbloqueie, mágico, incrível, sem complicação, descomplique, solução completa, de forma simples e rápida, leve seu negócio para o próximo nível, o futuro de, a melhor plataforma, com inteligência artificial de ponta. Say what the thing does.
- Claims without a source, like `Mais de 10 mil empresas confiam` or `10x mais rápido`, are asked about and removed if the user cannot confirm them.
- One way of addressing the reader on the whole screen. Brazilian products usually use `você`, never mixed with `tu`. Buttons use the infinitive, like `Salvar`, `Enviar`, `Cancelar`, or the imperative, but one of them across the screen.
- Short labels: `Buscar`, not `Pesquise qualquer coisa...`.
- Copy that reads translated, with English word order or an English word left in the middle of a sentence, gets rewritten as plain Portuguese in one register. Keep English only for terms people really use in Portuguese, like `login` or `app`, and do it the same way everywhere.
- Mock data uses Brazilian names, cities and plausible values, not `John Doe` or `$123,456`.

---

Written for the Lovable adaptation of unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), CC BY 4.0. Keep this credit in copies and adaptations.
