# Problemas comuns

**"Login falhou"**: the user or password in `netpa.toml` is wrong, or the password was changed. Ask the user to fix the file themselves. Never ask for the password in chat.

**"Não consegui ligar ao netPA"**: the sandbox has no network access to `secretaria.virtual.ensinolusofona.pt`. Tell the user that domain has to be allowed in the app's network settings for Cowork, then try again. Do not try other hosts.

**"formulário de sumário não encontrado"**: the lesson closed between `listar` and `lancar` (it turned Faltou), or netPA changed its page. Run `listar` again to see which.

**`✗` after posting**: the POST went out but netPA still shows the lesson as open. Possible reasons: a field netPA rejected, or netPA changed. Tell the user to check that lesson in the browser. Do not repeat the post.

**User logged out of netPA in the browser**: running the script seems to end the user's browser session (netPA probably allows one session per user). This is harmless. Mention it if the user is working in netPA at the same time.

**Faltou**: summaries not posted within the deadline (a few days after the lesson) are closed. Only an extension request in netPA ("pedido de extensão de lançamento") reopens them. The script can't do that.

## How the script talks to netPA (for debugging)

Base `https://secretaria.virtual.ensinolusofona.pt/netpa/`:
- login: POST `ajax?stage=loginstage` (`_user`, `_pass`, `_formsubmitstage=loginstage`, `_formsubmitname=login`, `ajax_mode=true`)
- lessons: GET `ajax/listaraulas/aulas?codeLetivo=<ano>&limit=-1…`. Each row's `accaoCalcField` holds the "Lançar" link while it's open.
- form: GET `page?stage=CreateEditSumario&…` (the Lançar link); form `createUpdateSumario`
- enrolled: POST `ajax/MarcarFaltasAlunos/totalPresencas` returns `"presenças:faltas:inscritos"` (the form HTML says 0)
- submit: POST `page?stage=createeditsumario` with every form field, `submitAction=Lançar` (netPA's JS copies the clicked button's label there; if it's empty the server re-renders the form and saves nothing), plus `nrPresencas`, `tipoAula` (1 Teórica, 2 Teórico-prática, 3 Prática, 4 Seminário, 5 Laboratorial), `titulo` (Resumo), `descricao` (Sumário, HTML with every non-ASCII character as an `&#NNNN;` entity, as CKEditor does)
