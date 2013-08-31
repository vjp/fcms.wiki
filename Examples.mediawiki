* Пример календарика на текущий месяц

{code}
<table>
<tr>
    <th>Пн</th>
    <th>Вт</th>
    <th>Ср</th>
    <th>Чт</th>            
    <th>Пт</th>
    <th>Сб</th>
    <th>Вс</th>            
</tr>
<cml:for startexpr='month()-(weekday(month())-1)*86400' endexpr='month()+(41-weekday(month()))*86400' delta='604800' var='wdt'>
<tr>
<cml:loop counter='7' var='dt' delta='86400'>
   <td><cml:date expr='env(wdt)+env(dt)' format='%d.%m'/></td>
</cml:loop>
</tr>
</cml:for>
</table>
{code}