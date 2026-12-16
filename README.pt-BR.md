# skill-superpowers

[English](README.md) | Português

Plugin do Claude Code com cinco skills do [obra/superpowers](https://github.com/obra/superpowers), refeitas para custar
**zero token até você chamar**. Cada skill só carrega quando você digita o comando dela. Nada é injetado quando a
sessão começa, e o Claude nunca escolhe uma sozinho.

## Conteúdo

- [Por que existe](#por-que-existe)
- [As skills](#as-skills)
- [Requisitos](#requisitos)
- [Instalar](#instalar)
- [Usar](#usar)
- [Regras que as skills seguem](#regras-que-as-skills-seguem)
- [Atualizar e desinstalar](#atualizar-e-desinstalar)
- [Limites](#limites)
- [Créditos](#créditos)
- [Licença](#licença)

## Por que existe

O plugin Superpowers original instala um hook `SessionStart` que injeta a skill `using-superpowers` em **toda**
sessão, e de novo a cada `/clear` e compactação. Essa skill manda o Claude procurar e usar skills antes de quase toda
resposta, e algumas skills abrem subagentes. Com orçamento de tokens apertado, isso soma rápido.

Este plugin mantém as cinco skills de maior valor e tira tudo o que carrega sozinho:

| original | aqui |
| --- | --- |
| hook `SessionStart` no início, no clear e na compactação | sem hook |
| `using-superpowers` injetada em toda sessão | não incluída |
| 15 skills, qualquer uma acionada pelo Claude | 5 skills, `disable-model-invocation: true` |
| planos e revisões com subagentes | tudo roda na própria sessão |

## As skills

| comando | o que faz |
| --- | --- |
| `/superpowers-systematic-debugging` | acha a causa raiz antes de corrigir: reproduz, rastreia, uma hipótese por vez |
| `/superpowers-verification-before-completion` | roda a verificação real e lê a saída antes de dizer "pronto" |
| `/superpowers-test-driven-development` | vermelho, verde, refatora: primeiro um teste que falha, depois o menor código que passa |
| `/superpowers-brainstorming` | transforma uma ideia solta num design aprovado, com perguntas curtas, antes de qualquer código |
| `/superpowers-writing-plans` | transforma um design num plano passo a passo com arquivos, código e verificações |

## Requisitos

- Claude Code (CLI, app desktop ou extensão de IDE) com suporte a plugins.
- Nada mais: as skills são só Markdown, sem scripts e sem dependências.

## Instalar

**Opção A: dentro do Claude Code** (digite na caixa de mensagem):

```
/plugin marketplace add lukeware-hub/skill-superpowers
/plugin install skill-superpowers@skill-superpowers
```

**Opção B: pelo terminal:**

```
claude plugin marketplace add lukeware-hub/skill-superpowers
claude plugin install skill-superpowers@skill-superpowers
```

**Opção C: peça ao Claude.** Diga: "instale o plugin skill-superpowers do marketplace lukeware-hub/skill-superpowers".
O Claude roda os comandos da opção B.

Depois **abra uma sessão nova** do Claude Code (ou reinicie o app). Confira com `claude plugin list`: deve aparecer
`skill-superpowers@skill-superpowers`, habilitado.

Se você tem o plugin `superpowers` original instalado, desinstale antes, senão o hook dele continua carregando em toda
sessão. Se tem cópias manuais em `~/.claude/skills/superpowers-*`, apague para as skills não carregarem duas vezes.

## Usar

Digite o comando no começo da mensagem, seguido do que precisa:

| você digita | o que recebe |
| --- | --- |
| `/superpowers-systematic-debugging o teste de login só falha no CI` | investigação da causa raiz e uma correção testada |
| `/superpowers-brainstorming botão de exportar CSV na página de relatório` | perguntas uma por vez e um design curto para aprovar |
| `/superpowers-writing-plans` (depois de um design) | um arquivo de plano com passos pequenos, cada um com sua verificação |
| `/superpowers-test-driven-development criar um helper slugify` | um teste falhando, o código e o teste passando |
| `/superpowers-verification-before-completion` | as verificações rodadas de novo, com a saída real, antes de qualquer afirmação |

A forma completa também funciona: `/skill-superpowers:superpowers-brainstorming`. Digitar só "superpowers" não faz nada.

## Regras que as skills seguem

- Uma skill só roda quando você digita o comando dela. O Claude não consegue iniciar uma sozinho.
- Sem subagentes. Revisões, checagens e execução de planos acontecem na sessão atual.
- Quando uma skill cita outra (por exemplo, debugging apontando para TDD), é só sugestão; você decide se chama.

## Atualizar e desinstalar

Atualizar (depois abra uma sessão nova):

```
claude plugin marketplace update skill-superpowers
claude plugin update skill-superpowers@skill-superpowers
```

Desinstalar:

```
claude plugin uninstall skill-superpowers@skill-superpowers
claude plugin marketplace remove skill-superpowers
```

## Limites

- Cinco das quinze skills originais. Worktrees, code review, agentes paralelos e execução de planos não estão aqui.
- O texto das skills segue o original 7.1.0 (commit `522986d`). Mudanças do original não entram sozinhas.
- `brainstorming` e `writing-plans` são longas, então chamar essas duas custa mais tokens que as outras três.

## Créditos

As skills foram escritas por Jesse Vincent e pelos contribuidores do Superpowers:
[obra/superpowers](https://github.com/obra/superpowers). Este repositório só muda como elas carregam. Veja o
[CHANGELOG.md](CHANGELOG.md) para as mudanças exatas.

## Licença

[MIT](LICENSE), mantendo o aviso de copyright original.
