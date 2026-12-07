# Desafio 2: relatório

**Aluno(a):** <Gabriel Schonfelder Felisberto>

## 1. Execução do pipeline

Cole o endereço da execução verde na aba **Actions** (a do commit do endpoint):

**Link:** https://github.com/gaschonfelder/mlops-facens-fork/actions/runs/47847142725

| Job | Duração |
|---|---|
| `testes` | 35s |
| `imagem` | 56s |

## 2. Imagem publicada

Em **Packages**, abra a imagem e copie o nome e a tag do commit (7 caracteres):

**Imagem:** `ghcr.io/gaschonfelder/mlops-facens-fork:90cfdf2`

## 3. O endpoint na imagem publicada

Cole a resposta do `curl` do passo 4:

```json
{"cnt":[55,27,20,12,11,33,180,509,727,353,207,233,296,277,257,290,456,866,847,602,426,336,253,171],"total":7444,"model_version":"8"}
```

## 4. Complete a tabela

| | Valor |
|---|---|
| Total previsto para 15/08/2012 | 7444 aluguéis |
| Hora com mais aluguéis previstos | 17h (866 aluguéis) |
| `model_version` | 8 |
| Hora com menos aluguéis previstos | 4h (11 aluguéis) |