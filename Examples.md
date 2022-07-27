* Пример календарика на текущий месяц

```html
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
```


* Что значит ```<cml:list expr='p(TECHPRM,cgi(1))'>```

```
cgi(1) - вытаскивает первый параметр из урла после имени шаблона
для http://<site>/_<templatename>/u14  - будет u14
p(<имя параметра>,<id объекта>)
то есть будет произведен расчет значения параметра TECHPRM для объекта переданного первым параметром из урла
судя по тому что тег <cml:list...> вернется список объектов
```

* Как сделать расстраничивание

```
Список страниц: <cml:pagination limit='100' expr='lowlist()'/>
<cml:list expr='lowlist()' orderby='_ID' ordertype='desc' pagination='1'>
....тело страницы список с выводом с заданной страницы
</cml:list>
```

* Пагинация с кастомными номерами страниц

```
<cml:list expr='lowlist(id(SITEBLOCKS))' pagination='1'>
  PAGE NAME: <cml:text  prm='_NAME'/> <br/>
</cml:list>  

<hr/>
<!--<cml:pagination limit='5' expr='lowlist(id(SITEBLOCKS))'/> -->
PAGE NUMBERS: 
    <cml:list container='5' expr='lowlist(id(SITEBLOCKS))'>
			<cml:if expr="_CONTAINERINDEX eq cgi('page')"> ACTIVE PAGE:[<cml:text expr='_CONTAINERINDEX'/>]  </cml:if>
			<cml:else>
				<cml:a pagenum='_CONTAINERINDEX'> PAGE: <cml:text expr='_CONTAINERINDEX'/>)</cml:a>
			</cml:else>
			<cml:container/>
		</cml:list>
```    

* Как фильтровать список

```
у  <cml:list> есть атрибут filterexpr
...
filterexpr - выражение рассчитываемое для каждого элемента списка - если расчет возвращает 1 то объект выводится в списке
...
то есть это выражение будет рассчитываться для каждого элемента и тебе нужно что то типа
filterexpr="p(NEW)==1" вернет список объектов у который параметр NEW равен 1
``` 

* Замена куска текста внутри параметра

```
gr(<имя параметра>,<что меняем>,<на что меняем>,<сколько штук обрабатываем за один раз>)
gr('PAGETEMPLATE','http://www.site.com','https://www.site.com',15)
```

* Выполнение запроса к базе

```
vCMS::Proxy::DBQuery("ALTER TABLE vlshist ADD `user` varchar(50) default NULL")
```

* Что прописать в шаблон чтоб отдавался 404-ый статус
```
<cml:include set404='1'/>
```