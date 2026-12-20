# photocraft-modelos

Arquivos de modelos de IA usados pelo PhotoCraft (build com extensões) para recursos opcionais.
O programa baixa estes arquivos sob demanda; eles **não** vêm dentro do executável.

Files with AI models used by the PhotoCraft extensions build for optional features.
The program downloads them on demand; they are **not** bundled in the executable.

## Conteúdo / Contents

| Release | Arquivo | Uso |
|---|---|---|
| `upscayl-realesrgan-x4plus-v1` | `upscayl-realesrgan-x4plus.zip` | Upscale 2x/3x/4x (Real-ESRGAN x4plus, executável `upscayl-bin.exe`) |

SHA-256 de `upscayl-realesrgan-x4plus.zip`:

```
94522BB8E6C15B9BFB22D652AA9B1930E8BF5A0A2464DF06DBC651578987533A
```

O PhotoCraft confere este hash depois do download e recusa o arquivo se não bater.

Estrutura do zip:

```
upscayl/bin/upscayl-bin.exe
upscayl/bin/vcomp140.dll
upscayl/models/realesrgan-x4plus.bin
upscayl/models/realesrgan-x4plus.param
```

## Licenças / Licenses

Veja [LICENSES.md](LICENSES.md). Estes arquivos são de terceiros; este repositório apenas os hospeda.
See [LICENSES.md](LICENSES.md). These files belong to third parties; this repository only hosts them.
