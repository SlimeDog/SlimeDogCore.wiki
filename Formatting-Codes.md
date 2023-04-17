Java Minecraft formatting code equivalencies for [legacy](https://minecraft.fandom.com/wiki/Formatting_codes) and [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formats. Both legacy codes and MiniMessage tags are supported by plugins that incorporate SlimeDogCore. Other plugins may recognize only one of them.

⚠️ Use one formatting scheme only; do not mix-and-match.

🚩 **§** is the defined legacy marker, but **&** may be substituted in most contexts, and is the more common usage. It is shown in the following table. Some plugins recognize both markers; some recognize only one of them.

### Color codes
<table>
  <tr> <th>legacy<br>code</th> <th>MiniMessage<br>tag </th> <th>MiniMessage<br>hex</th> <th>observed*<br>hex</th> </tr>
  <tr> <td>&0 </td> <td align="left">&lt;black>       </td> <td>&lt;#000000></td>       <td>#000000</td>          </tr>
  <tr> <td>&1 </td> <td align="left">&lt;dark_blue>   </td> <td>&lt;#0000AA></td>       <td>#000697</td>          </tr>
  <tr> <td>&2 </td> <td align="left">&lt;dark_green>  </td> <td>&lt;#00AA00></td>       <td>#009600</td>          </tr>
  <tr> <td>&3 </td> <td align="left">&lt;dark_aqua>   </td> <td>&lt;#00AAAA></td>       <td>#009797</td>          </tr>
  <tr> <td>&4 </td> <td align="left">&lt;dark_red>    </td> <td>&lt;#AA0000></td>       <td>#9B0000</td>          </tr>
  <tr> <td>&5 </td> <td align="left">&lt;dark_purple> </td> <td>&lt;#AA00AA></td>       <td>#980097</td>          </tr>
  <tr> <td>&6 </td> <td align="left">&lt;gold>        </td> <td>&lt;#FFAA00></td>       <td>#FF9600</td>          </tr>
  <tr> <td>&7 </td> <td align="left">&lt;gray>        </td> <td>&lt;#AAAAAA></td>       <td>#969696</td>          </tr>
  <tr> <td>&8 </td> <td align="left">&lt;dark_gray>   </td> <td>&lt;#555555></td>       <td>#424242</td>          </tr>
  <tr> <td>&9 </td> <td align="left">&lt;blue>        </td> <td>&lt;#5555FF></td>       <td>#3444FC</td>          </tr>
  <tr> <td>&a </td> <td align="left">&lt;green>       </td> <td>&lt;#55FF55></td>       <td>#3CFA41</td>          </tr>
  <tr> <td>&b </td> <td align="left">&lt;aqua>        </td> <td>&lt;#55FFFF></td>       <td>#2DFAFB</td>          </tr>
  <tr> <td>&c </td> <td align="left">&lt;red>         </td> <td>&lt;#FF5555></td>       <td>#FF413F</td>          </tr>
  <tr> <td>&d </td> <td align="left">&lt;purple>      </td> <td>&lt;#FF55FF></td>       <td>#FC42FA</td>          </tr>
  <tr> <td>&e </td> <td align="left">&lt;yellow>      </td> <td>&lt;#FFFF55></td>       <td>#FEF93D</td>          </tr>
  <tr> <td>&f </td> <td align="left">&lt;white>       </td> <td>&lt;#FFFFFF></td>       <td>#FAFAFA</td>          </tr>
</table>

&midast; "observed hex" equivalencies were produced on a Mac Minecraft client at noon, with light level 15 and with _Options: Video Settings: Brightness: Bright_

### Format codes
<table>
  <tr> <th>legacy<br>code</th> <th>MiniMessage<br>tag  </th> <th>MiniMessage<br>alias</th> </tr>
  <tr> <td>&l </td> <td align="left">&lt;bold>         </td> <td>&lt;b>              </td> </tr>
  <tr> <td>&m </td> <td align="left">&lt;strikethrough></td> <td>&lt;st>             </td> </tr>
  <tr> <td>&n </td> <td align="left">&lt;underlined>   </td> <td>&lt;u>              </td> </tr>
  <tr> <td>&o </td> <td align="left">&lt;italic>       </td> <td>&lt;i>              </td> </tr>
  <tr> <td>&r </td> <td align="left">&lt;reset>        </td> <td>                    </td> </tr>
</table>

<br>By default, MiniMessage is extremely lenient, and any invalid tags will simply be ignored. Any tags left unclosed at the end of an input string will be automatically closed.

In [strict](https://docs.advntr.dev/minimessage/format.html#strict-mode) mode, MiniMessage tags must be closed, in reverse order of opening. For example
>&lt;bold>&lt;red>some text&lt;/red>&lt;/bold>

SlimeDogCore used the default (lenient) mode.