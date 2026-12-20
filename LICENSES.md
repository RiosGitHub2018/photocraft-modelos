# Licenças dos componentes / Component licenses

Os arquivos de `upscayl-realesrgan-x4plus.zip` pertencem aos seus autores e seguem as licenças dos
projetos de origem. Este repositório só os hospeda, **sem modificações**, para uso pessoal do PhotoCraft
do autor deste repositório.

| Componente | Origem | Licença |
|---|---|---|
| `upscayl-bin.exe` (cliente de linha de comando, ncnn/Vulkan) | https://github.com/upscayl/upscayl-ncnn | **AGPL-3.0** — texto em [LICENSE-upscayl-ncnn-AGPL-3.0.txt](LICENSE-upscayl-ncnn-AGPL-3.0.txt) |
| Modelo `realesrgan-x4plus` (Real-ESRGAN) | https://github.com/xinntao/Real-ESRGAN | BSD-3-Clause (conforme o projeto de origem; conferir lá) |
| ncnn (motor de inferência, embutido no executável) | https://github.com/Tencent/ncnn | BSD-3-Clause (conforme o projeto de origem; conferir lá) |
| `vcomp140.dll` (runtime OpenMP do Visual C++) | Microsoft | Redistribuível (Visual C++ Redistributable) |

## Código-fonte do executável / Source code

O `upscayl-bin.exe` aqui hospedado **não foi modificado**. O código-fonte correspondente está em
https://github.com/upscayl/upscayl-ncnn (a AGPL-3.0 exige que ele seja oferecido a quem recebe o executável).

O aplicativo Upscayl (https://github.com/upscayl/upscayl) **não** é distribuído aqui. O PhotoCraft executa o
`upscayl-bin.exe` como um processo separado.

## Pedido de remoção / Takedown

Se você é autor de algum componente e quer a remoção ou a correção desta atribuição, abra uma issue neste repositório.
