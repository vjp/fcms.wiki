use cmlutils;


отсылка письма
<code>
email({
  to=><emailto>
  subject=><subject>
  message=><message>
  from=><emailfrom>
  charset=><charset>
  html=><is html> 
  objid=><id объекта источника данных для письма>  
  letterid=><id объекта с шаблоном письма>  
})
</code>

поиск яндекса
<code>
yandexsearch('поисковый запрос',глубина поиска для поиска по интернету (default=10))
</code>
возвращает список

поиск яндекса по сайту
<code>
sitesearch('поисковый запрос',{site=>'<сайт, по умолчанию хост с которого запускается>',page=>'номер страницы, по умолчанию 0'}
</code>

возвращает
wordstat => статистика по поисковому запросу
found => количество страниц
result => список (string=>строка , url =>урл страницы)
