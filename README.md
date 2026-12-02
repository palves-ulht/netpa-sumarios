# netpa-sumarios

Plugin para o Claude (Claude Code e Cowork) e Copilot CLI que prepara e lança os
sumários semanais no netPA da Universidade Lusófona.

Na pasta de uma cadeira, basta dizer **"preenche os sumários"**. O Claude:
1. vê no netPA que aulas estão por lançar;
2. escreve os sumários (teóricas e práticas) a partir dos materiais da cadeira:
   plano, slides, fichas;
3. mostra-os e **só lança depois de dizer que sim**;
4. confirma no netPA que ficaram lançados.

## Instalar

No Claude Code:

```
/plugin marketplace add parroz/netpa-sumarios
/plugin install netpa-sumarios@netpa-sumarios
```

Precisa de Python 3.11 ou mais recente. O script só usa a biblioteca standard.

## Configurar (uma vez)

### 1. `netpa.toml`

Copie [`netpa.exemplo.toml`](netpa.exemplo.toml) para a pasta da cadeira com o
nome `netpa.toml` e mude:

| Campo | O que pôr |
|---|---|
| `user` | o seu utilizador do netPA |
| `ano_letivo` | o ano letivo no formato do netPA, por exemplo `"202627"` |
| `uc` | opcional: o código da UC (o número entre parênteses no netPA) para ver só essa cadeira |

O ficheiro também pode ficar numa pasta acima de todas as cadeiras, ou em
`~/.config/netpa/netpa.toml`.

### 2. Password

**No Mac**, guarde-a no Keychain, no seu terminal (pede a password sem a mostrar):

```bash
security add-generic-password -s netpa -a <seu-utilizador> -w
```

**No Cowork** (sem Keychain), escreva `password = "..."` no `netpa.toml`. Nesse
caso a pasta não pode estar partilhada nem no git. Nunca dê a password ao Claude
no chat.

O Cowork tem de ter acesso à rede para `secretaria.virtual.ensinolusofona.pt`.

### 3. O seu estilo (opcional, recomendado)

Copie [`estilo.exemplo.md`](estilo.exemplo.md) para a pasta da cadeira como
`sumarios/estilo.md` e ponha lá alguns sumários que já lançou e notas sobre as
suas turmas. O Claude segue esse estilo. Sem ele, usa regras genéricas.

## Onde ficam as coisas

```
<pasta da cadeira>/
├── netpa.toml            # configuração pessoal (não partilhar)
└── sumarios/
    ├── estilo.md         # o seu estilo e notas das turmas
    └── 2026-10-05.toml   # um ficheiro por semana: o registo do que foi lançado
```

## Limitações

- Aulas em **Faltou** (fora de prazo) não podem ser lançadas pela web: é preciso
  pedir extensão no netPA ou lançar pela app móvel.
- Se o netPA tiver 0 inscritos numa turma, recusa as presenças por defeito; o
  Claude pergunta quantos alunos estiveram.
- O script usa as páginas internas do netPA, não uma API oficial. Uma
  atualização do netPA pode estragá-lo.
- Correr o script pode terminar a sessão do netPA aberta no browser.

## Licença

MIT — ver [LICENSE](LICENSE).
