# Avisos de terceros

NexoraSys reúne trabajo propio y de terceros. La licencia MIT del archivo
[LICENSE](LICENSE) cubre solo el código propio. Todo lo que aparece aquí conserva su
autoría y su licencia, y la MIT no lo relicencia.

Si eres autor de algún componente y quieres corregir su atribución o pedir que se retire,
abre un [issue](https://github.com/t4ifi/NexoraSys/issues).

## Proyecto de origen: KaliSetupBeta

NexoraSys evolucionó a partir de [KaliSetupBeta](https://github.com/ZLCube/KaliSetupBeta),
de [ZLCube](https://github.com/zlcube). **Ese repositorio no publica una licencia**
(comprobado el 2 de enero de 2027), así que NexoraSys no puede conceder permisos sobre sus
archivos. Para reutilizarlos, consulta con su autor.

Proceden de él, sin cambios o modificados:

| Archivos | Contenido |
|---|---|
| `Components/` | Temas, iconos, fuentes, fondos y configuración de EWW, Findex, Picom, Neofetch, GTK, i3lock y panel. Son propios los scripts de `xfce4-panel/genmon/` |
| `Config/` | Kitty, Rofi, Powerlevel10k y utilidades de `Config/bin/`. Es propio `Config/fastfetch/` |
| `docs/preview/` | Todas las capturas de pantalla |
| `scripts/screenshot`, `scripts/whichSystem.py` | Partieron de los archivos del mismo nombre. La MIT cubre solo los cambios propios |

KaliSetupBeta reunía a su vez trabajo de otros autores, que acredita sin detallar qué
aportó cada uno: [mehedirm6244](https://github.com/mehedirm6244),
[LinuxScoop](https://github.com/linuxscoop), [xJackSx](https://github.com/xJackSx/),
[Mr.Pr1ngl3s](https://github.com/MrPr1ngl3s) y [S4vitar](https://github.com/s4vitar).

## Componentes con licencia conocida

| Componente | Ubicación | Autoría | Licencia |
|---|---|---|---|
| Iconos Nordzy, variante modificada | `Components/Nordzy-cyan-dark-MOD/` | [Nordzy](https://github.com/MolassesLover/Nordzy-icon) y los autores citados en [AUTHORS](Components/Nordzy-cyan-dark-MOD/AUTHORS) | GPL-3.0, en [COPYING](Components/Nordzy-cyan-dark-MOD/COPYING) |
| Hack (Nerd Font) | `Components/fonts-hack/` | Source Foundry Authors y Bitstream | [MIT y Bitstream Vera](https://github.com/source-foundry/Hack/blob/master/LICENSE.md) |
| JetBrains Mono | `Components/fonts/` | The JetBrains Mono Project Authors | [OFL-1.1](https://scripts.sil.org/OFL) |
| JetBrains Mono (Nerd Font) | `Components/fonts/` | JetBrains s.r.o. | [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0) |
| Cousine (Nerd Font) | `Components/fonts/` | Google | [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0) |
| Roboto y Roboto Condensed | `Components/fonts/` | Google | [Apache-2.0](http://www.apache.org/licenses/LICENSE-2.0) |
| Rubik | `Components/fonts/` | The Rubik Project Authors | [OFL-1.1](https://scripts.sil.org/OFL) |
| Iosevka | `Components/fonts/` | Renzhi Li (Belleve Invis) | [OFL-1.1](https://scripts.sil.org/OFL) |

Las licencias de las fuentes son las que declara cada archivo en sus metadatos.

## Componentes por confirmar

No se ha podido confirmar el origen exacto o la licencia de estos archivos. No des por hecho
que puedes reutilizarlos.

| Componente | Ubicación | Qué se sabe |
|---|---|---|
| Temas Everblush para GTK y XFWM | `Components/GTK-XFWM-Everblush-Theme/` | [Everblush/gtk](https://github.com/Everblush/gtk) es MIT, pero estos archivos no coinciden con su versión actual |
| Tema Everblush para Kvantum | `Components/Kvantum/` | Sus metadatos lo atribuyen a Vinceliuice, con cambios de mehedirm6244 |
| Barra lateral EWW | `Components/eww/` | Incluida en KaliSetupBeta. Hay una configuración relacionada en [Miserable_Xfce](https://github.com/mehedirm6244/Miserable_Xfce), de mehedirm6244, que no publica una licencia |
| Fuente `feather.ttf` | `Components/fonts/` | No incluye datos de autoría ni de licencia |
| Fondos de pantalla | `Components/wallpapers/` | Tres nombres de archivo apuntan a Unsplash: Andre Benz, Kevin Bosc y Yoal Desurmont. Los demás no indican autor |

## Software que se descarga al instalar

El instalador obtiene otros programas de sus repositorios oficiales o de los paquetes del
sistema, como Powerlevel10k, EWW, i3lock-color, Findex, los cursores Radioactive Nord y
LibreWolf. No se distribuyen con NexoraSys y cada uno conserva su licencia. El archivo
`templates/apt/librewolf.asc` es la clave pública de LibreWolf.
