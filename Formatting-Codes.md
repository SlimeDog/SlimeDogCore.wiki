Table of formatting code equivalencies for [legacy](https://minecraft.fandom.com/wiki/Formatting_codes) and [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formats.

Note that **§** may be used in place of **&** in most contexts, but some plugins do not recognize **§**.

<table>
  <tr> <th>legacy<br>code</th> <th>MiniMessage<br>code</th> <th>MiniMessage<br>hex</th> <th>observed*<br>hex</th> </tr>
  <tr> <td>&0 </td> <td align="left">&lt;black>       </td> <td>&lt;#000000></td>       <td>#000000</td>          </tr>
  <tr> <td>&1 </td> <td align="left">&lt;dark_blue>   </td> <td>&lt;#0000AA></td>       <td>#000697</td>          </tr>
  <tr> <td>&2 </td> <td align="left">&lt;dark_green>  </td> <td>&lt;#00AA00></td>       <td>#009600</td>          </tr>
  <tr> <td>&3 </td> <td align="left">&lt;dark_aqua>   </td> <td>&lt;#00AAAA></td>       <td>#009797</td>          </tr>
  <tr> <td>&4 </td> <td align="left">&lt;dark_red>    </td> <td>&lt;#AA0000></td>       <td>#9b0000</td>          </tr>
  <tr> <td>&5 </td> <td align="left">&lt;dark_purple> </td> <td>&lt;#AA00AA></td>       <td>#980097</td>          </tr>
  <tr> <td>&6 </td> <td align="left">&lt;gold>        </td> <td>&lt;#FFAA00></td>       <td>#ff9600</td>          </tr>
  <tr> <td>&7 </td> <td align="left">&lt;gray>        </td> <td>&lt;#AAAAAA></td>       <td>#969696</td>          </tr>
  <tr> <td>&8 </td> <td align="left">&lt;dark_gray>   </td> <td>&lt;#555555></td>       <td>#424242</td>          </tr>
  <tr> <td>&9 </td> <td align="left">&lt;blue>        </td> <td>&lt;#5555FF></td>       <td>#3444fc</td>          </tr>
  <tr> <td>&a </td> <td align="left">&lt;green>       </td> <td>&lt;#55FF55></td>       <td>#3cfa41</td>          </tr>
  <tr> <td>&b </td> <td align="left">&lt;aqua>        </td> <td>&lt;#55FFFF></td>       <td>#2dfafb</td>          </tr>
  <tr> <td>&c </td> <td align="left">&lt;red>         </td> <td>&lt;#FF5555></td>       <td>#ff413f</td>          </tr>
  <tr> <td>&d </td> <td align="left">&lt;purple>      </td> <td>&lt;#FF55FF></td>       <td>#fc42fa</td>          </tr>
  <tr> <td>&e </td> <td align="left">&lt;yellow>      </td> <td>&lt;#FFFF55></td>       <td>#fef93d</td>          </tr>
  <tr> <td>&f </td> <td align="left">&lt;white>       </td> <td>&lt;#FFFFFF></td>       <td>#fafafa</td>          </tr>
</table>
"observed hex" equivalencies were produced on a Mac Minecraft client at light level 15.

#### &nbsp;
In [strict](https://docs.advntr.dev/minimessage/format.html#strict-mode) mode, MiniMessage and hex codes must be closed, in order. For example
```
&lt;bold>&lt;red>some text&lt;/red>&lt;/bold>
```
