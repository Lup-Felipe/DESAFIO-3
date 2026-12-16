# Desafio 03 — Festival Ilha do Som

Onde e por que o festival perdeu dinheiro? Cruzamos as vendas por horário com os relatos do público (14 e 15/11/2026) para achar o ponto crítico e propor um plano de ação para a diretoria.

> ✏️ **Antes de entregar:** troquem tudo o que estiver marcado com `[preencher ...]`. Os itens de nomes e link dependem do squad; a Pergunta 3 e o Resumo dependem de rodar o notebook com o `vendas_original.csv` completo.

## 1. Squad

| Integrante | Trilha |
|---|---|
| `[preencher: nome]` | Ciência de Dados |
| `[preencher: nome]` | Automação |

## 2. Ferramenta usada

Python (pandas, matplotlib e seaborn). Notebook: `analise/analise.ipynb`.

## 3. Planilha do squad

`[preencher: link da cópia da planilha modelo, com compartilhamento "Qualquer pessoa com o link: Leitor"]`

## 4. Como fizemos

1. **Tratamento das vendas:** padronizamos os nomes dos setores (ignorando caixa, acentos e espaços), recalculamos a faixa horária a partir do horário, convertemos `R$ 1.239,64` em número, padronizamos `estoque_zerado` e removemos as linhas repetidas. Conferimos o resultado com os números da aba LEIA-ME. Base tratada: `dados/vendas_tratada.csv`.
2. **Preparação dos relatos:** criamos `faixa_horaria` a partir de `data_hora` e separamos os relatos de problema (Fila, Estoque, Pagamento) dos 4 pontos de venda: 39 dos 49 relatos.
3. **Cruzamento:** resumimos vendas e relatos por local × faixa horária (14 e 15/11 somados) e juntamos as duas tabelas pelo par local/setor + faixa.
4. **Mapas de calor e variação:** um mapa de vendas e um de relatos; a variação de cada faixa é comparada com a faixa anterior do mesmo local.
5. **Ponto crítico:** entre as células em que as vendas caíram, escolhemos a de mais relatos de problema (desempate pela maior queda percentual).

## 5. Mapas de calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

## 6. Respostas às 3 perguntas

**1) Em qual horário e setor houve mais reclamação?** Considerando relatos de Fila, Estoque e Pagamento nos 4 pontos de venda: o par com mais reclamações é **Praça de Alimentação, 20h - 22h (10 relatos)**. Por local, lidera o Bar Central (12 relatos); por horário, 20h - 22h concentra 22 dos 39 relatos.

**2) Qual foi o principal motivo das reclamações em cada local?**

| Local | Principal motivo | Relatos |
|---|---|---|
| Bar Central | Fila | 5 de 12 |
| Bar Lagoa | Empate: Fila e Pagamento | 3 de 7 cada |
| Bar Palco Principal | Pagamento | 4 de 9 |
| Praça de Alimentação | Estoque | 5 de 11 |

**3) Onde e quando as reclamações coincidem com a queda nas vendas? Que problema mais fez o festival perder dinheiro?**
`[preencher após rodar o notebook com o vendas_original.csv completo: ponto crítico, variação das vendas, problema que mais custou dinheiro e o número que sustenta]`

## 7. Resumo (contrato de saída)

| Campo | Valor |
|---|---|
| ponto_critico | `[preencher]` |
| principal_motivo | `[preencher]` |
| qtd_relatos_ponto_critico | `[preencher]` |
| variacao_vendas | `[preencher]` |
| recomendacoes | `[preencher]` |

## 8. Recomendações para a diretoria

> **Rascunho para o squad revisar.** As três recomendações abaixo partem dos relatos (49 mensagens) e dos dados operacionais do Bar Central, que estão completos nas duas noites. Ajustem depois de ver o ponto crítico e a variação das vendas, e escrevam em conjunto, como pede o desafio.

1. **Praça de Alimentação:** reforçar a reposição das barracas mais procuradas antes das 20h. Estoque é o principal motivo ali (5 de 11 relatos) e a faixa 20h - 22h concentra 10 relatos.
2. **Bar Central:** abrir mais caixas e treinar os atendentes entre 18h e 20h. Os 4 relatos dessa faixa são de Fila e, na base de vendas, 7 das 8 meias horas dela têm só 2 caixas abertos.
3. **Pagamento nos quatro pontos de venda:** montar um plano de contingência para queda de maquininha e de sistema (conexão reserva e uma segunda forma de cobrar). Pagamento aparece nos quatro locais (13 relatos) e é o principal motivo no Bar Palco Principal (4 de 9).

Para o campo `recomendacoes` do Resumo, usem o formato: `1) ... 2) ... 3) ...`

## Arquivos

| Caminho | O que é |
|---|---|
| `dados/vendas_original.csv` | base de vendas como veio da produtora |
| `dados/relatos.csv` | relatos do público |
| `dados/vendas_tratada.csv` | vendas depois da limpeza (gerada pelo notebook) |
| `analise/analise.ipynb` | notebook com todo o passo a passo |
| `analise/requirements.txt` | bibliotecas usadas |
| `imagens/` | mapas de calor e gráficos do bônus |
