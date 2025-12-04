---
banner: https://i.imgur.com/lnv2DcH.jpeg
cssclasses:
  - dataview-simple-list
  - file_centered
  - grid
ian1: 0
ian20: 0
john1: 0
john20: 0
mike1: 0
mike20: 0
peter1: 0
peter20: 0
---
> [!column|no-title 2]
>> [!date] Session Date
>> <% tp.file.creation_date("LLL") %>
>
>> [!location] Starting Location
>>
>
>> [!character] Characters Met
>> 
>
>> [!item] Items Found
>> 

>

> [!dice-rolls]- Dice Rolls
>
> <br/>
>
>> [!column|no-title 3]
>>> [!infobox|wikipedia wtall]
>>> ###### Ian
>>> | Natural 1's | Natural 20's |
>>> | :----: | :----: |
>>> | `$= dv.paragraph(dv.current().file.frontmatter.ian1)` | `$= dv.paragraph(dv.current().file.frontmatter.ian20)` | 
>>
>>> [!infobox|wikipedia wtall]
>>> ###### John
>>> | Natural 1's | Natural 20's |
>>> | :----: | :----: |
>>> | `$= dv.paragraph(dv.current().file.frontmatter.john1)` | `$= dv.paragraph(dv.current().file.frontmatter.john20)` |
>>>
>>> <br/>
>>> 
>>> ###### Peter
>>> | Natural 1's | Natural 20's |
>>> | :----: | :----: |
>>> | `$= dv.paragraph(dv.current().file.frontmatter.peter1)` | `$= dv.paragraph(dv.current().file.frontmatter.peter20)` |
>>
>>> [!infobox|wikipedia wtall]
>>> ###### Mike
>>> | Natural 1's | Natural 20's |
>>> | :----: | :----: |
>>> | `$= dv.paragraph(dv.current().file.frontmatter.mike1)` | `$= dv.paragraph(dv.current().file.frontmatter.mike20)` |

