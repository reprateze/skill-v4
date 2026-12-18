# Como usar com o Gemini

O fluxo usa duas habilidades: `requisitos-extracao` (o levantamento, numa conversa com três turnos) e
`requisitos-revisao` (opcional: revisão independente, numa conversa nova). Os scripts rodam no seu computador, entre
um passo e outro.

## 1. Criar as habilidades (uma vez)

No Gemini: Habilidades, Criar, Enviar, e escolha a pasta `gemini/habilidades/requisitos-extracao/`. Repita com
`gemini/habilidades/requisitos-revisao/`.

- Apague ou desative as habilidades das versões anteriores (`requisitos-1-extracao`, `requisitos-2-consolidacao`,
  `requisitos-3-revisao` e as de `requisitos-1-preparacao` a `requisitos-4-documento`), para o Gemini não escolher
  uma delas por engano.
- Use o modelo mais forte disponível (Pro, com raciocínio). O modelo rápido tende a resumir e "consertar" fala.
- Mudou o `SKILL.md`? Envie a pasta de novo.

## 2. Rodar uma reunião

O jeito mais simples é o modo ao vivo (`python demo.py nova reuniao.txt --nome "..."`): ele copia cada pedido e confere
cada arquivo baixado. Na mão, os passos são estes:

| Passo | Onde | O que fazer |
|---|---|---|
| 0 | terminal | `python -m requisitos 0 reuniao.txt --nome "Nome da reunião"` (se tiver roteiro, salve como `execucao-gemini/roteiro.md` antes) |
| Privacidade | você | Preencha `participantes.md` (papel de cada pessoa) e `sigilosos.txt`; depois `python -m requisitos anonimizar` |
| Turno 1 | Gemini, conversa nova | Anexe os arquivos de `enviar/` e peça: `@requisitos-extracao Extraia os requisitos desta reunião. Turno 1: contexto, objetivo, requisitos e pendências.` Depois: `python -m requisitos 1 resposta.txt` |
| Turno 2 | mesma conversa | `Turno 2: agora os critérios de aceite de todos os requisitos do turno 1.` Depois: `python -m requisitos 2 resposta.txt` |
| Turno 3 | mesma conversa | `Turno 3: agora o escopo e a cobertura do roteiro.` Depois: `python -m requisitos 3 resposta.txt` (gera o documento) |
| Revisão (opcional) | Gemini, conversa **nova** | `python -m requisitos revisao` prepara `enviar/` (transcrição, `requisitos.json`, participantes). Anexe e peça: `@requisitos-revisao Revise o levantamento anexado contra a transcrição e aponte os problemas.` Depois: `python -m requisitos revisao resposta.txt` (documento com o Anexo E) |

Dicas que vieram dos testes:

- Chame a habilidade com `@requisitos-extracao` (ou `@requisitos-revisao`) no primeiro pedido. Sem o `@`, o Gemini pode
  não ativá-la.
- A revisão precisa de uma conversa **nova**: na mesma conversa do levantamento, ela deixa de ser independente.
- Cole o pedido com Ctrl+V em vez de digitar: um pedido diferente pode confundir o modelo sobre qual turno é.
- Antes de uma demonstração, limpe a pasta Downloads.

## Quando der erro

O fluxo grava `correcao.txt` e já copia o texto. Cole na **mesma conversa** da resposta que deu erro, pegue a nova resposta e rode o mesmo
comando de novo. Esse ciclo é normal: é a conferência fazendo o papel de trava.

## Resposta longa

A habilidade pede que o Gemini divida uma resposta longa em vários blocos de código, cada um um JSON completo. O script junta
sozinho. Se ainda assim ele escrever `CONTINUA`, diga "continue" e passe todos os pedaços:
`python -m requisitos 1 r1.txt r2.txt`.

`python -m requisitos status` mostra em que passo você está.

## Glossário (18/12/2026)

Suba o `glossario.md` da raiz do projeto **nos arquivos da habilidade** de extração (e na de consolidação, quando
houver), junto com as habilidades atualizadas. Com ele, a IA usa o termo certo ("Apelis", e não "apeliz") nos textos,
e o trecho citado continua como está na fala. Termo fora do glossário, ou sem glossário, vira a pendência
"Termo a verificar", como antes. Linha com o termo entre colchetes (`[SEPS]`) está a confirmar e é ignorada.

Esse arquivo vai para o Gemini **sem anonimização**: não ponha nele nome de cliente nem termo sigiloso. Termo de um
cliente vai num `glossario.md` dentro da pasta da execução, e o roteiro vai num `roteiro.md` (ou `.txt`) também na
pasta: o `anonimizar` passa os dois pela mesma anonimização da transcrição e o fluxo anexa nas etapas. `.docx` e `.pdf`
não são anexados (não dá para anonimizar): salve como `.md`.
