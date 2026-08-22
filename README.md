# Calculadora de dose — foslevodopa/foscarbidopa

Ferramenta de apoio à conversão da levodopa oral para infusão subcutânea contínua de
foslevodopa/foscarbidopa (Vyalev), conforme o método da bula aprovada pela **Anvisa**
(registro 198600023).

Desenvolvida na **Clínica DM Plus** — São Paulo, Brasil.

## Como usar

Abra o link, ou baixe o `index.html` e clique duas vezes. Não precisa instalar nada.

## O que ela calcula

1. **Equivalente de levodopa (EL)** — soma das formulações orais, com fator 1 para liberação
   imediata e 0,75 para liberação prolongada, multiplicada uma única vez pelo fator do inibidor
   da COMT (entacapona × 1,33, opicapona × 1,50). Agonistas dopaminérgicos, inibidores da MAO-B
   e amantadina não entram.
2. **Taxa basal contínua** — `[ EL × 0,92 × 1,41 ] ÷ 240 ÷ horas de vigília`, com conferência
   pela tabela da bula, avisos automáticos quando o valor cai fora da faixa programável do
   Vyafuser (0,15 a 1,25 mL/h) e opção de conversão reduzida (2/3, 1/2, 1/3) para perfis de risco.
3. **Dose de ataque** — a partir da primeira dose matinal de levodopa.
4. **Dose extra** — com o equivalente em levodopa.
5. **Taxas alternativas** — baixa e alta, definidas por porcentagem da basal.

Ao final, gera um bloco de texto pronto para colar no prontuário.

## Privacidade

**Nenhum dado é enviado, gravado ou compartilhado.** Todo o cálculo acontece no navegador de
quem usa. A página não tem servidor, banco de dados, cookie de rastreamento nem analytics.
Fechou a aba, nada permanece.

## Aviso

Ferramenta de apoio à decisão. Não substitui o julgamento clínico individual nem a bula
aprovada do medicamento. A responsabilidade pela prescrição é sempre do médico assistente.
Sem vínculo comercial com o fabricante.

## Licença

[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.pt-br) — uso e
compartilhamento livres com atribuição, sem uso comercial e sem versões modificadas.
Ver [`LICENSE`](LICENSE) para o porquê dessa escolha.

Encontrou um erro ou tem sugestão de melhoria? Abra uma *issue* aqui ou escreva para a clínica.
