# Astra SPARK 6.0.0 — The Sims 3

Overlay gráfico e de iluminação **interno ao render** para The Sims 3, entregue como proxy Direct3D 9 (x86) + launcher/supervisor (x64). Não altera `TS3.exe`, não modifica packages do jogo e é totalmente reversível.

> **Atalho principal no jogo:** pressione **`Shift + F12`** para abrir/fechar o menu do hook (overlay Astra).

| Arquivo | Função |
| --- | --- |
| `AstraSparkHook.dll` | Hook Direct3D 9 x86 (instalado como `d3d9.dll`): pós-processamento, iluminação, sombras, reflexos, DOF, AO, skins PBR, overlay, captura, RefPack e shaders internos |
| `Astraspark64bits.exe` | Launcher/supervisor x64 self-contained: instala, inicia o jogo, prioriza I/O e mantém o worker |

Os dois arquivos ficam em `The Sims 3\Game\Bin`, ao lado de `TS3.exe`. Não precisa de .NET instalado, não contém código/ativos da EA e não mexe em DRM/licenciamento.

---

## Novidades da versão 6.0.0

- **DOF ajustável** baseado no depth INTZ, com autofocus no centro ou distância manual, abertura/força e raio máximo de blur. Roda no passe de cena **antes da UI**, então a interface do jogo e o overlay Astra ficam nítidos. Personagens visíveis (Sims, roupas, cabelo, olhos, pets) são protegidos por máscara de material + profundidade e nunca desfocam.
- **AO (GTAO)** ajustável em força, raio e qualidade (`Low`/`Medium`/`High`/`Ultra`), com intensidade própria para Sims.
- **Reflexos SSR em ruas/calçadas/pisos** restritos às famílias de materiais selecionadas (`roads`, `ExteriorFloors`, `Floors`) com cobertura completa das variantes do `Shaders_Win32.precomp`.
- **Skins PBR oleosas** para os shaders de pele de **Create-A-Sim** e **in-game (live mode)**, mantidos separados: SSS quente, filme oleoso multi-lobo, Fresnel, gotas de suor, poros e reflexo procedural de céu.
- **Céu procedural** com nuvens compartilhadas entre céu e sombras de nuvem no mundo inteiro.
- **Grama/flores 3D procedurais** somente sobre grama (nunca em rua, calçada, piso, areia, água ou rocha), com sombras projetadas no chão.
- **Sombras de arbustos** por ray-march em screen-space respeitando alpha/recorte do material.
- **Iluminação entre andares** (externa e interna, por aberturas de escada), com paredes alinhadas sem faixa/degrau nas emendas.
- **Pickers removidos da GUI**: os materiais e skins já selecionados ficam preservados no `astra-graphics.ini` e nos overrides internos.

---

## Instalação

### Instalador (recomendado)

Artefatos em `release/`:

- `release/built/Astra SPARK Setup 6.0.0.exe` — instalador Windows (NSIS, com desinstalador)
- `release/built/Astra SPARK 6.0.0.exe` — Windows portable
- `release/built/Astra SPARK-6.0.0.AppImage` — Linux (Bottles/Wine/Proton)
- `release/AstraSPARK-6.0.0.zip` — payload manual (DLL + launcher + texturas + README)
- `release/AstraSPARK-6.0.0-source.zip` — código-fonte completo
- `release/SHA256SUMS-6.0.0.txt` — hashes dos artefatos

O instalador detecta a pasta `Game\Bin` do jogo (Bottles, Wine, Steam/Proton, Snap, Program Files/Origin) e também permite escolher manualmente.

### Manual

Copie para `The Sims 3\Game\Bin`:

```text
AstraSparkHook.dll          (hook)
d3d9.dll                    (cópia do hook, usada como proxy)
Astraspark64bits.exe        (launcher)
AstraSpark\Textures\        (opcional: palmeiras, folhas LOD, troncos e telhados)
