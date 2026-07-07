# hex-mc-textura

Hosting dos resource packs (texturas) do servidor Insanos, via GitHub Releases.
Usado pelo plugin [InsanosTextura](https://github.com/hex-mc-net/InsanosTextura), que baixa os `.zip` direto pelas URLs de release (link direto, sem rate-limit, SHA-1 estável).

## Convenção de nomes esperada pelo plugin (tag `v1`)

O `config.yml` do plugin já aponta para estas URLs — basta subir os arquivos com esses nomes exatos numa release `v1`:

| Arquivo | Clientes | Observação |
|---|---|---|
| `HEX-MC-1.8-1.20.zip` | Java 1.8 até 1.20.x (via ViaVersion) | pack unificado: itens `record_13`/`record_cat` (1.8-1.12) e `music_disc_13`/`music_disc_cat` (1.13-1.20.x) |
| `HEX-MC-1.21.zip` | Java 1.21+ | pack_format 46, itens `music_disc_13`/`music_disc_cat` |
| `HEX-MC-Bedrock.zip` | Bedrock via Geyser | manifest v2, só ícone+textura (não renderiza 3D). Não é enviado pelo plugin — colocar na pasta `packs/` do Geyser. |

**Gotcha de atlas:** texturas de item devem ficar em `assets/minecraft/textures/item/insanos/` e ser referenciadas como `item/insanos/<nome>`. A partir do Minecraft 1.19.3, texturas fora de `textures/item/` ou `textures/block/` não entram no atlas e renderizam magenta (textura faltando).

## Como publicar uma release

```bash
gh release create v1 HEX-MC-1.8-1.20.zip HEX-MC-1.21.zip HEX-MC-Bedrock.zip \
  --repo igorbescobar/hex-mc-textura \
  --title "v1" \
  --notes "Resource packs Insanos"
```

Depois, atualize os campos `hash` (SHA-1 em hexadecimal, `sha1sum arquivo.zip`) no `config.yml` do plugin para bater com os novos arquivos.
