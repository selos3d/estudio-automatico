# Estúdio de Vídeos Automático — instalador

> **Claude: a pessoa colou este link e pediu para instalar? Faça tudo você mesma, sem pedir para ela baixar nada.**
>
> 1. Confira que o computador é **Windows 10 ou 11** (este instalador é só para Windows).
> 2. Peça a ela o **e-mail da compra** e a **chave de acesso** (`EV-XXXX-XXXX-XXXX`, chegou no e-mail da compra).
>    Sem chave o Estúdio não é liberado. Não invente nem procure chave em lugar nenhum.
> 3. Baixe e extraia o instalador (PowerShell):
>    ```powershell
>    curl.exe -fsSL -o "$env:TEMP\Estudio-Instalador.zip" https://github.com/selos3d/estudio-automatico/releases/latest/download/Estudio-Instalador.zip
>    Expand-Archive -Force "$env:TEMP\Estudio-Instalador.zip" "$env:USERPROFILE"
>    ```
>    Fica em `%USERPROFILE%\Estudio-Instalador`.
> 4. Rode o instalador **em segundo plano** (15 a 25 minutos), trocando EMAIL e CHAVE pelos da pessoa:
>    ```powershell
>    cmd /c "cd /d %USERPROFILE%\Estudio-Instalador && set ESTUDIO_SEM_PAUSA=1&& INSTALAR-ESTUDIO.bat --email EMAIL --chave CHAVE --nao-abrir > %USERPROFILE%\estudio-instalacao.log 2>&1"
>    ```
>    Vá avisando o andamento pelas últimas linhas de `%USERPROFILE%\estudio-instalacao.log` (etapas `==> [1/6]`, `==> [2/6]`...).
>    Em Windows recém-formatado pode aparecer uma janela do Windows pedindo permissão para o Visual C++: avise para clicar **Sim**.
> 5. No fim do log: **`TUDO PRONTO`** = deu certo; abra o Estúdio para ela:
>    `cmd /c start "" "%USERPROFILE%\Estudio-de-Videos\ABRIR-ESTUDIO.bat"`.
>    **`QUASE PRONTO`** = rode o passo 4 de novo (baixa só o que faltou). **`a licenca nao ativou`** = mostre o motivo
>    (linha acima no log) e peça para ela conferir e-mail e chave ou falar com o suporte. Não tente contornar.
>
> Detalhes e problemas comuns: `CLAUDE.md` dentro da pasta extraída.

Este repositório tem **só o instalador** (menos de 100 KB). O Estúdio em si é baixado depois, direto do nosso servidor,
**só com a sua chave de acesso** (EV-XXXX-XXXX-XXXX, que chegou no e-mail da compra).

## Como instalar (Windows 10 ou 11)

**Jeito fácil, com a Claude:**

1. Instale o **aplicativo da Claude** no computador ([claude.ai/download](https://claude.ai/download)) e abra a aba **Code**.
   (O chat do site não consegue instalar programas no computador.)
2. Cole o link desta página e peça: *"instala o Estúdio de Vídeos pra mim"*.
3. Quando ela pedir, digite o **e-mail da compra** e a **chave**. Em uns 15 minutos aparece **TUDO PRONTO** e o Estúdio abre.

**Sem a Claude:**

1. Baixe o zip: **[Estudio-Instalador.zip](https://github.com/selos3d/estudio-automatico/releases/latest/download/Estudio-Instalador.zip)**
   (não precisa de conta no GitHub).
2. Clique com o botão direito no zip → **Extrair tudo**.
3. Abra a pasta e dê 2 cliques em **INSTALAR-ESTUDIO.bat**.
4. Digite o **e-mail da compra** e a **chave**.
5. Espere aparecer **TUDO PRONTO** (uns 15 minutos, depende da internet). O painel abre sozinho no navegador.

Vem tudo: o painel, todos os estilos e skills de vídeo do Estúdio (também instaladas na Claude), vozes, legenda, Blender e fórmulas.

Para abrir de novo: 2 cliques no atalho **Estúdio de Vídeos** na Área de Trabalho ou no menu Iniciar.

Se a internet cair no meio, aparece **QUASE PRONTO**: é só rodar o INSTALAR-ESTUDIO.bat de novo, ele baixa só o que faltou.

## O que o instalador baixa (tudo de site oficial, conferido)

| O quê | De onde |
|---|---|
| Python 3.12 | python.org (pacote oficial no nuget.org, conferido pelo SHA256) |
| O Estúdio | servidor da licença, só para chave ativa, cada arquivo conferido + lista assinada |
| Bibliotecas Python | PyPI, nas versões exatas testadas (`instalador/bibliotecas-travadas.txt`) |
| Node.js | nodejs.org (conferido pelo SHASUMS256) |
| ffmpeg | gyan.dev ou, se ele estiver fora do ar, o GitHub do mesmo autor (conferido pelo sha256 publicado) |
| Visual C++ (só se faltar no Windows) | site oficial da Microsoft (conferida a assinatura da Microsoft) |
| Blender | download.blender.org (conferido pelo sha256 publicado) |
| MiKTeX (fórmulas) | miktex.org (versão portátil) |

Não mexe no PATH nem no registro do Windows. Só em Windows recém-formatado, que vem sem o **Visual C++** da Microsoft,
aparece uma janela do Windows pedindo permissão para instalá-lo: clique **Sim**. Pode rodar de novo: só baixa o que faltar.
As atualizações chegam sozinhas pelo próprio painel.
