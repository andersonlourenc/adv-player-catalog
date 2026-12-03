# ADV Player Catalog

Catálogo de vídeos com audiodescrição consumido pelo ADV Player. Este repositório é responsável por armazenar ou referenciar os vídeos, manter os arquivos ADV e publicar o `catalog.json`.

O aplicativo Player apenas consulta esse catálogo. Para alterar a lista exibida, a mudança deve ser feita neste repositório e depois publicada no servidor correspondente.

## Estrutura atual

```text
catalog.json          # índice consumido pelo Player
videos/               # vídeos e ADVs atualmente referenciados
descriptions/         # pasta auxiliar para ADVs publicados separadamente
```

Os itens atuais do `catalog.json` utilizam URLs para arquivos dentro de `videos/`. A pasta `descriptions/` só será utilizada quando o campo `advUrl` de um item apontar para ela.

## Formato do catálogo

```json
{
  "version": 1,
  "videos": [
    {
      "id": "demonstracao",
      "title": "Vídeo de demonstração",
      "language": "pt-BR",
      "videoUrl": "https://raw.githubusercontent.com/andersonlourenc/adv-player-catalog/main/videos/demonstracao.mp4",
      "advUrl": "https://raw.githubusercontent.com/andersonlourenc/adv-player-catalog/main/videos/demonstracao.adv"
    }
  ]
}
```

Cada item deve possuir um identificador único, um título, o idioma da audiodescrição e URLs HTTPS para o vídeo e o arquivo ADV.

### Regras dos campos

| Campo | Regra |
| --- | --- |
| `version` | deve ser `1` |
| `videos` | deve ser uma lista |
| `id` | não pode ser vazio nem repetido |
| `title` | nome apresentado na lista do Player |
| `language` | tag reconhecida, como `pt-BR`, `en-US` ou `es` |
| `videoUrl` | endereço HTTPS válido do vídeo |
| `advUrl` | endereço HTTPS válido do arquivo ADV |

O Player rejeita o catálogo quando há campo obrigatório ausente, identificador duplicado, idioma inválido ou URL sem HTTPS.

## Como adicionar um conteúdo

### 1. Prepare o par

Tenha um vídeo e um arquivo ADV correspondente. Para a organização local do repositório, mantenha nomes-base iguais:

```text
videos/demonstracao.mp4
videos/demonstracao.adv
```

O ADV deve ser revisado antes da publicação: texto, idioma, tempos, volume, velocidade e tom precisam estar corretos. O Player aceita arquivos UTF-8 e também possui fallback para ISO-8859-1.

### 2. Adicione os arquivos

Copie o vídeo e o ADV para `videos/`, ou publique o ADV em `descriptions/` quando essa separação for necessária. Arquivos grandes podem ser publicados por uma Release do GitHub, desde que o endereço final seja HTTPS e possa ser acessado pelo Android.

### 3. Edite o JSON

Adicione um objeto dentro de `videos`:

```json
{
  "id": "demonstracao",
  "title": "Vídeo de demonstração",
  "language": "pt-BR",
  "videoUrl": "https://raw.githubusercontent.com/andersonlourenc/adv-player-catalog/main/videos/demonstracao.mp4",
  "advUrl": "https://raw.githubusercontent.com/andersonlourenc/adv-player-catalog/main/videos/demonstracao.adv"
}
```

Use um `id` diferente dos demais. Não deixe vírgula sobrando no último item da lista.

### 4. Confira os endereços

Abra o `catalog.json`, o vídeo e o ADV pelos endereços que serão usados no aparelho. O JSON pode estar válido mesmo quando um arquivo está inacessível, foi renomeado ou exige autenticação.

### 5. Teste no Player

Depois de publicar:

1. abra o ADV Player;
2. selecione `Catálogo online`;
3. atualize a lista deslizando para baixo;
4. confira título e idioma;
5. abra o vídeo;
6. confirme o início da audiodescrição e os controles de reprodução.

## Como substituir ou remover

Para substituir um conteúdo, mantenha o mesmo `id` e atualize as URLs, título ou idioma. Para remover, exclua o objeto correspondente do `catalog.json`. Depois publique a alteração e atualize a lista no Player.

## Publicação e Git

Antes do commit:

```powershell
git status
git diff --check
```

Depois de revisar o JSON e testar os arquivos:

```powershell
git add catalog.json videos descriptions
git commit -m "catalog: add accessible video"
git push origin main
```

O Player consulta o endereço configurado do catálogo. Portanto, o conteúdo só aparecerá depois que o arquivo atualizado estiver disponível no endereço publicado.

## Cuidados

- Use somente conteúdos cuja distribuição seja autorizada.
- Mantenha créditos e licenças no README quando o conteúdo não for próprio.
- Use HTTPS em todas as URLs.
- Não coloque senhas, tokens ou dados pessoais no JSON.
- Evite endereços temporários que expiram.
- Verifique se o ADV e o vídeo continuam acessíveis após o push.

## Créditos

- **Big Buck Bunny** - Copyright 2008 Blender Foundation / [bigbuckbunny.org](https://www.bigbuckbunny.org/). Distribuído sob a licença [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/).
- **Caminandes: Llama Drama** - Pablo Vazquez, Beorn Leonard e Francesco Siddi; música e som de Jan Morgenstern. Fonte: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Caminandes-_Llama_Drama_-_Short_Movie.ogv). Licença [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/).
- **Caminandes: Gran Dillama** - Blender Foundation. Fonte: [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Caminandes_-_Gran_Dillama_-_Blender_Foundation%27s_new_Open_Movie.webm). Licença [Creative Commons Attribution-ShareAlike 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
