# skill-v4: conversa única + revisão independente

Gera o documento de levantamento de requisitos a partir da transcrição de uma reunião do Google Meet, para o analista
não precisar rever a gravação. A IA (Gemini, por habilidades) **lê a reunião uma vez, numa conversa com três turnos**;
se o analista quiser, **uma segunda conversa revisa o resultado sem mexer nele**. Scripts Python locais conferem cada
trecho citado e montam o documento.

Esta versão junta o melhor das duas anteriores, que usavam **os mesmos scripts e as mesmas regras de extração**:
a conversa única do [skill-v3](https://github.com/reprateze/skill-v3) e a revisão independente do
[skill-v2](https://github.com/reprateze/skill-v2) (ramo `etapas-separadas`). A consolidação separada da v2 saiu.

## Fluxo

```
Transcrição do Meet (.txt ou .docx)
  -> [script]  Preparação: numera as falas ([T-001]...) e tira só ruído certo (cumprimentos, teste de áudio, despedidas)
  -> [script]  Privacidade: nomes viram papéis, termos sigilosos viram <MARCADOR>, e-mail/telefone/CPF/CNPJ saem
  -> [Gemini]  Levantamento (conversa nova, três turnos): 1) contexto, objetivo, requisitos e pendências
               2) critérios de aceite  3) escopo, cobertura e falas importantes que ficaram de fora
  -> [script]  Depois de cada turno: acha a fala de cada trecho citado e confere; o que falhar volta para o Gemini
  -> [script]  Monta o documento padrão (Markdown e Word), sem IA
  -> [Gemini]  Revisão independente (opcional, conversa nova): lê a reunião e o resultado e só aponta problemas
  -> [script]  Confere os apontamentos e monta o documento de novo, com o Anexo E
  -> [analista] Revisão pelo Anexo A, pelo Anexo E e pelo falas-sem-citacao.md
```

| Etapa | Habilidade | Anexos | O que devolve |
|---|---|---|---|
| Turno 1 | `requisitos-extracao` | `transcricao.md`, `participantes.md` | contexto, objetivo, requisitos, pendências |
| Turno 2 | mesma conversa | nenhum | critérios de aceite |
| Turno 3 | mesma conversa | nenhum | escopo, cobertura, pendências de "possível requisito não extraído" |
| Revisão (opcional) | `requisitos-revisao` | `transcricao.md`, `requisitos.json`, `participantes.md` | apontamentos: omissão, status, valor, interpretação, evidência |

Por que cada etapa é assim:

- **Extração, critérios e escopo ficam juntos.** Os sinais de que uma parte precisa de um agente próprio são equipe dona
  diferente, domínio distinto e reutilização por outro agente. Esses três passos não têm nenhum: mesma equipe, mesmas
  regras de RF/RNF, mesma forma de citar, mesmos scripts. Separados (como na v2), a consolidação lia só um recorte da
  reunião; juntos, critérios e escopo são escritos por quem leu a reunião inteira. Na medição de 10/12/2026, separar em
  etapas não mudou a interpretação: as duas formas erraram nos mesmos pontos.
- **Três turnos, e não uma resposta só.** O limite do Gemini web está no tamanho da resposta, não da leitura: o JSON
  completo de uma reunião de 37 minutos já passa de 80 KB. Turnos com fronteira clara evitam resposta cortada.
- **A revisão é a única etapa separada.** Ela tem outro papel (não produz nada, só aponta) e o valor dela está em ser
  independente: uma conversa nova, que não viu o levantamento sendo feito. Na mesma conversa, o modelo tende a confirmar
  o que escreveu. É o princípio de QA: quem testa não é quem desenvolveu. Não altera nada: cada apontamento vai para o
  Anexo E e o analista decide. É opcional porque custa uma segunda leitura da reunião. Travas: no máximo 10
  apontamentos; o script recusa levantamento reescrito; refazer um turno descarta a revisão antiga.
- **A validação não é um agente.** É feita por script (resolvedor e validador), é determinística e roda depois de cada
  turno e da revisão.
- **O documento sai de script.** O que está no documento é exatamente o que passou na conferência.
- **Trecho literal, nunca ID digitado.** O modelo copia um trecho curto da fala (`{"trecho": "..."}`) e o
  resolvedor acha a fala e põe `[T-034] [00:05:00]`. Trecho que não existe não passa. Muletas como "né" e "tipo" são
  ignoradas ao comparar, porque a IA recebe a fala crua.

O limite dos scripts: eles conferem que cada citação existe e aponta para a fala certa, não que a interpretação está certa.
Por isso existem a revisão independente e a revisão do analista.

## O código

O código é um pacote Python, `requisitos/`, dividido pelo momento do fluxo em que cada parte trabalha:

| Pasta / módulo | O que faz |
|---|---|
| `preparacao/` | Antes da IA. `leitura`: lê o Meet (TXT ou DOCX), o Teams (VTT/DOCX) ou texto. `falas`: junta e numera as falas. `ruido`: decide o que é ruído certo. `transcricao`: grava a transcrição numerada e o `limpeza.md`. `anonimizacao`: troca nomes e termos sigilosos antes de qualquer envio e, no fim, devolve os termos reais numa cópia do documento (`--restaurar`) |
| `conferencia/` | Depois da IA. `respostas`: lê a resposta do Gemini (em pedaços, cortada ou sem as cercas). `resolvedor`: troca cada trecho citado pelo ID e horário da fala. `validador/`: confere IDs, horários, citações, listas fechadas e a coerência do JSON. `pontos_chave`: falas importantes que nenhum item citou |
| `documento/` | Sem IA. `gerador`: monta o documento padrão a partir do JSON conferido. `word`: Markdown para Word (LibreOffice ou, no Windows, o próprio Word) |
| `fluxo.py` | Chama os módulos na ordem certa depois de cada resposta e prepara os anexos do passo seguinte (`python -m requisitos`) |
| `ao_vivo.py` | Modo ao vivo: acompanha a pasta de downloads, copia os pedidos e confere cada resposta (`python demo.py`) |
| `plataforma.py` | O que muda entre Windows e Linux: área de transferência, abrir arquivo, pasta de downloads |

Regras da organização:
- **Cada módulo faz uma coisa.** Os de `preparacao/`, `conferencia/` e `documento/` não sabem que o Gemini existe: recebem
  arquivos e devolvem arquivos. Quem conhece as etapas é o `fluxo.py`; quem conhece a tela e os downloads é o `ao_vivo.py`.
- **Cada módulo roda sozinho**, para testar ou usar fora do fluxo: `python -m requisitos.conferencia.validador --help`.
- **Sem dependências externas**: só a biblioteca padrão do Python 3.8+, para rodar em qualquer computador da empresa.

## Como usar

Precisa de Python 3.10 ou mais novo. Não há dependências externas. Antes da primeira vez, crie as duas habilidades no
Gemini (veja `gemini/COMO-USAR.md`).

### Modo ao vivo (recomendado)

```bash
python demo.py nova reuniao.txt --nome "Nome da reunião"
python demo.py revisao        # opcional, depois do documento: revisão independente
```

O terminal para na privacidade (você preenche o papel de cada pessoa e os termos sigilosos e aperta Enter) e depois
acompanha a pasta de downloads. No turno 1 ele copia o pedido e abre a pasta com os anexos: no Gemini é abrir uma
conversa nova, Ctrl+V, arrastar os arquivos e baixar a resposta. Nos turnos 2 e 3 é só Ctrl+V na mesma conversa. Se a
conferência reprovar, a correção já fica copiada para colar na mesma conversa. No fim, o Word abre sozinho. A revisão
usa uma conversa nova, com os anexos que o terminal indica.

Para ver o fluxo com a reunião de exemplo: `python demo.py exemplo`. Plano B, sem Gemini: `python demo.py gravada` em
outro terminal (veja `demo/LEIA-ME.md`).

No Windows, use `py -3` no lugar de `python`, no PowerShell, dentro da pasta do projeto.

### Linha de comando

```bash
python -m requisitos 0 reuniao.txt --nome "Nome da reunião" --pasta execucoes/minha-reuniao
# preencher participantes.md e sigilosos.txt
python -m requisitos anonimizar --pasta execucoes/minha-reuniao
python -m requisitos 1 resposta-turno-1.txt --pasta execucoes/minha-reuniao
python -m requisitos 2 resposta-turno-2.txt --pasta execucoes/minha-reuniao
python -m requisitos 3 resposta-turno-3.txt --pasta execucoes/minha-reuniao        # gera o documento
python -m requisitos revisao --pasta execucoes/minha-reuniao                       # opcional
python -m requisitos revisao resposta-revisao.txt --pasta execucoes/minha-reuniao  # documento com o Anexo E
```

## O documento

Seções 1 a 6 (contexto e objetivo, escopo, regras de negócio, requisitos não funcionais, critérios de aceite,
pendências) e os anexos: A (pontos de atenção), B (cobertura do roteiro), C (notas de rastreabilidade), D (texto de cada
fala citada) e E (apontamentos da revisão independente, quando ela roda). Sai anonimizado e, para uso interno, com os
nomes reais.

## Limites conhecidos

- O uso do Gemini é manual: uma conversa com três pedidos (mais uma conversa, se fizer a revisão), colando ou baixando
  cada resposta.
- As respostas gravadas da demonstração (`demo/gravadas/`) cobrem os três turnos; não há revisão gravada.
- A revisão foi testada no computador (resposta escrita à mão e cinco erros plantados, todos barrados), mas **ainda não
  rodou no Gemini**. Falta medir a v4 com e sem revisão contra os gabaritos de `testes/`, em pelo menos 3 rodadas.
- Sem a revisão, a v4 gera exatamente os mesmos arquivos que a v3 (conferido com as respostas gravadas).
- Reuniões acima de 2h rodam do mesmo jeito, mas nunca foram medidas contra gabarito. O script avisa.
- A anonimização troca só o que está em `participantes.md` e `sigilosos.txt`. Nome que ninguém marcou passa.
- Os horários do Google Meet são aproximados: o Meet só marca o horário a cada ~5 minutos.
- No Windows, o modo ao vivo e a conversão para Word pelo próprio Word foram adaptados, mas não testados numa máquina real.

## Estrutura

```
demo.py                     atalho do modo ao vivo (python demo.py exemplo)
requisitos/                 o código (pacote Python)
  preparacao/               leitura, falas, ruido, transcricao, anonimizacao
  conferencia/              respostas, resolvedor, validador/, pontos_chave
  documento/                gerador, word
  fluxo.py                  o fluxo passo a passo (python -m requisitos)
  ao_vivo.py                modo ao vivo
  plataforma.py             Windows e Linux
gemini/                     habilidades e guia de uso
demo/                       reunião de exemplo, arquivos de privacidade e respostas gravadas
testes/                     reuniões de teste com gabarito
```

Transcrições e execuções (`execucao*/`, `execucoes/`, incluindo as pastas `privado/`) ficam fora do repositório, pelo
`.gitignore`. O histórico deste repositório começa no do skill-v3, de onde ele foi copiado.
