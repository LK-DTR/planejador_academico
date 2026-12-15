# Planejador Acadêmico — UTFPR Apucarana

Ferramenta web para o aluno de engenharia entender a matriz curricular do seu curso e montar a grade do semestre seguinte: o que já foi concluído, o que está **liberado**, o que está **travado** (e por quê) e em que ordem destravar.

Projeto da disciplina **Oficina de Integração 1** — Engenharia de Computação, UTFPR Câmpus Apucarana.

- **Equipe:** Lucas Dutra e Kaio Araujo

---

## O problema

A matriz curricular do Portal do Aluno é uma tabela longa com mais de 100 linhas entre obrigatórias e optativas,
com pré-requisitos em forma de código e regras como "período mínimo". Descobrir o que está liberado e o que está travado,
seja por pré-requisito ou por dependência (DP), exige cruzar tudo à mão.

## Engenharia reversa aplicada

A **solução de referência** é a própria página "Matrizes Curriculares" do Portal do Aluno.

Fizemos engenharia reversa da página salva pelo navegador (`.mhtml`) para recuperar o modelo de dados que o portal usa, e construímos a camada de interpretação que falta.

### Etapas da extração

1. **Captura:** salvar a página da matriz do portal como `.mhtml` (Ctrl+S no navegador).
2. **Decodificação do MIME multipart:** o `.mhtml` empacota o HTML, CSS e imagens; a tabela está na parte `text/html` cuja URL termina em `mptabcursograde.inicio?p_curscodnr=<curso>`.
3. **Decodificação do conteúdo:** quoted-printable, charset `windows-1252`.
4. **Leitura da tabela:** cada disciplina é uma linha `<tr>` com 18 células. Colunas usadas: período, `[OPT]` (grupo de optativas), código, nome, carga horária total, pré-requisitos.
5. **Interpretação do campo de pré-requisitos**, que aceita:
    - códigos de disciplina, um por linha (ex.: `CDEL1A` e `GAEL1A`);
    - restrição de período mínimo, no formato `Período:N`.
6. **Geração do modelo:** `{ code, name, period, ch, reqs[] }` por disciplina.

Esboço do passo 2 a 4 em Python:

```python
import email, re
from email import policy

msg = email.message_from_binary_file(open("matriz.mhtml", "rb"), policy=policy.default)
parte = next(p for p in msg.walk()
             if p.get("Content-Location", "").endswith("mptabcursograde.inicio?p_curscodnr=19"))
html = parte.get_payload(decode=True).decode("windows-1252", errors="replace")

linhas = re.findall(r"<tr[^>]*>(.*?)</tr>", html, flags=re.S)
disciplinas = [re.findall(r"<t[dh][^>]*>(.*?)</t[dh]>", l, flags=re.S) for l in linhas]
disciplinas = [c for c in disciplinas if len(c) == 18]   # linhas de disciplina
```

> **Privacidade:** o `.mhtml` exportado contém nome e matrícula do aluno. Não versione o arquivo original; extraia só a matriz (sem o cabeçalho do portal) antes de publicar.

---

## O que o sistema faz

| Aba           | Função                                                                                                                                                            |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mapa**      | Matriz em grafo: concluída, liberada ou travada. Ao clicar numa travada, mostra a cadeia de pré-requisitos faltantes na ordem em que devem ser cursados.          |
| **Grade**     | Montagem de até 3 rascunhos de grade, com detecção de conflito de horário e exportação em CSV para futura implementação de outras funcionalidades.                |
| **Simulador** | Previsão de formatura a partir das disciplinas concluídas e de um limite de carga horária por semestre. Reserva o TCC 1 e o TCC 2 para os dois últimos semestres. |

Também exporta a matriz em JSON e guarda o progresso no navegador (`localStorage`).

Cursos incluídos (dados corretos): Engenharia de Computação, Elétrica, Civil, (Câmpus Apucarana).

Cursos incompletos (dados fictícios): Engenharia Têxtil e Química (Câmpus Apucarana).

### Regras implementadas

- **Desbloqueio:** uma disciplina fica liberada quando todos os pré-requisitos estão concluídos.
- **Período do aluno:** é o período até o qual a soma das horas pendentes atinge 240 h. O aluno pode adiantar disciplinas de até 2 períodos à frente.
- **Conflito de horário:** duas turmas ocupando o mesmo código de horário (ex.: `2M1` = segunda, 1º horário da manhã).
- **Requisitos que não são disciplinas** (Atividades Complementares, Enade, Estágio, Extensão) ficam fora do mapa e do simulador.

---

## Arquitetura

```
Portal do Aluno (.mhtml)
        │  extração (engenharia reversa)
        ▼
Modelo de dados  { code, name, period, ch, reqs[] }
        │
        ▼
Processamento  ── desbloqueio · período do aluno · conflitos · simulador
        │
        ▼
Interface web  ── Mapa · Grade · Simulador
```

O projeto é só software, sem hardware nem sensores. As camadas são fonte de dados, extração, modelo, processamento e interface.

## Como executar

É um único arquivo HTML, sem dependências de build nem servidor.

1. Baixe `planejadorAcademico.html`.
2. Abra no navegador.

(O sistema funciona 100% offline.)

---

## Validação

### Dados contra o portal (Engenharia Elétrica)

Comparamos o modelo do planejador com a matriz extraída do portal. Nas **63 disciplinas obrigatórias**, código, período, carga horária e pré-requisitos de disciplina coincidem.

### Testes unitários da lógica

11 casos executados sobre as funções reais do sistema (Elétrica): **10 passam, 1 falha de propósito**, documentando uma limitação conhecida.

| #   | Caso                                                                                       | Resultado |
| --- | ------------------------------------------------------------------------------------------ | --------- |
| T1  | Sem pré-requisito concluído, Cálculo 2 fica travada                                        | ✅        |
| T2  | Com Cálculo 1 e Geometria Analítica, Cálculo 2 é liberada                                  | ✅        |
| T3  | Só com Cálculo 1, Cálculo 2 segue travada e falta 1 pré-requisito                          | ✅        |
| T4  | A cadeia de Análise de Circuitos 2 inclui Química Geral, Materiais Elétricos e Circuitos 1 | ✅        |
| T5  | Aluno no início não pode puxar disciplina do 8º período                                    | ✅        |
| T6  | Disciplina concluída aparece como concluída                                                | ✅        |
| T7  | Duas turmas no mesmo horário geram 1 conflito                                              | ✅        |
| T8  | Turmas em horários distintos não geram conflito                                            | ✅        |
| T9  | Simulador encaixa todas as disciplinas (9 semestres a partir do zero)                      | ✅        |
| T10 | Nenhum semestre simulado passa do limite de 420 h                                          | ✅        |
| T11 | Disciplina com "Período mínimo 5" fica travada para aluno do 4º período                    | ❌        |

### Desempenho

Medido em Chromium headless: cálculo dos status da matriz inteira em torno de 0,07 ms; simulação completa até a formatura em torno de 2,4 ms.

---

## Limitações conhecidas

- **Período mínimo não é tratado.** Quatro disciplinas obrigatórias da Elétrica (IEEL5A, OIEL5A, IAEL7A, OIEL7B) exigem `Período:N` no portal e o sistema as trata como sem pré-requisito (teste T11).
- **Optativas** são representadas por blocos genéricos de carga horária, sem os pré-requisitos individuais de cada uma.
- **Os dados do montador de grade são fictícios.** As turmas, os horários, os professores, as salas e as vagas da aba Grade são gerados pelo sistema e não correspondem à oferta real da UTFPR. O portal não foi usado como fonte de horários; a aba serve para demonstrar a detecção de conflitos e a montagem da grade.
- **Marcação manual** das disciplinas concluídas; não há distinção entre "reprovada/DP" e "não cursada", nem estado "cursando".
- A regra dos 240 h e o limite de 2 períodos à frente devem ser conferidos com o regulamento da UTFPR.
- Os dados de Têxtil e Química ainda são fictícios por falta do `.mhmtl` destes.

## Próximos passos

1. Tratar `Período:N` como restrição de período mínimo.
2. Importar o **histórico do aluno** do portal para marcar as concluídas automaticamente (mesma técnica de extração).
3. Usar as **equivalências** entre matrizes que o portal já informa.
4. Incluir as optativas com seus pré-requisitos reais.
5. Estados de DP e "cursando".
6. Validar as demais matrizes e publicar o parser como ferramenta do repositório.

## Viabilidade

- **Custo de prototipagem:** sem hardware; arquivo estático que pode ser hospedado gratuitamente (por exemplo, GitHub Pages).
- **Escala:** o formato da matriz é padronizado no portal, então o mesmo método de extração serve para outros cursos e câmpus da UTFPR.

## Equipe

| Integrante    | Atribuição                                     |
| ------------- | ---------------------------------------------- |
| [Lucas Dutra] | [extração de dados e lógica de pré-requisitos] |
| [Kaio Araujo] | [interface e simulador]                        |

**Disciplina:** Oficina de Integração 1 · Engenharia de Computação · UTFPR Apucarana
