#### Функции

 - ```add (<UPID>,<PRMVALUESHASHREF>)``` - создание нового нижнего объекта (<UPID> - id объекта к которому добавлеям, <PRMVALUESHASHREF> - ссылка на хеш параметр=>значение)

 - ```backref (<UPPERID>,<PRM>,<CONDITION>,<ID>)``` - обратная ссылка, список объектов находящихся ниже UPPERID ссылающихся на объект ID в параметре PRM с выполняющимся условием CONDITION (если <UPPERID>=0 или не задан, возвращаются все объекты ссылающиеся параметром PRM на текущий

 - ``` calcgt (<expr1>,<expr2>) ``` - возвращает 1 если expr1 больше expr2
 - ``` calclt (<expr1>,<expr2>) ``` - возвращает 1 если expr1 меньше expr2

 - ```cgi (<PRMNAME>)``` - возвращает значение cgi параметра PRMNAME, возможны числовые занчения PRMNAME - тогда вернется заданный параметр из урла после имени шаблона, служебный параметр view возвращает имя шаблона. Примеры:
``` http://site.com/_TEMPLATE/678/679?q=test  cgi(1)=678 cgi(2)=679 cgi(q)=test cgi(view)=TEMPLATE```

 - clear

 - ```clear_history (<LIMIT>)``` - очищает историю изменения параметров, LIMIT - количество очищаемых значений, по умолчанию 1000000, возвращает количесвто строк оставшихся в таблице истории значений. Оптимизация таблицы (очитска дискового пространства происходит только после полной очистки таблицы истории) 

 - clearcache() - очищает сохраненный кеш

 - count (<list expression>) - возвращает количество элементов в списке
Пример:
``` count(lowlist()) ```

 - csv (<OBJID>) - возвращает cvs файл собранный из шаблона PAGETEMPLATE объекта <OBJID>
 - days
 - days2sec
 - dev () - возвращает 1 при включенном  режиме разработки
 - distinct
 - distlist
 - env

 - ```email (<%opts>)``` - отправляет письмо, опции
     - to - адреса, куда отсылать, через запятую
     - from - адрес отправителя
     - message	- текст письма
     - subject	- тема письма	
     - html  - флаг тела письма в HTML
     - charset - кодировка письма
     - letterid - id объекта письма, параметры этого объекта LETTERTO LETTERFROM LETTERTEXT LETTERSUBJECT LETTERHTML заменяют параметры функции
     - objid - объект относительно которого может процесситься шаблон 
     - csv - флаг csv-файла в теле письма
     - log - флаг включения логирования текста письма в системе

  Пример
    ```email({	from=>'webadmin@moccklad.ru',
	to=>$cemail,
	subject=>"Онлайн-заказ $zid",
	message=>p(PAGETEMPLATE,id(CLIENTORDERLETTER)),
        html=>1,
	log=>1
    });```

	
 - ```equal(<a>,<b>)```  - ```<a> eq <b>```

 - fs (<prm>,<pattern>,<up>) - возвращает список id объектов ниже <up> со значением параметра <prm>=<pattern>
 - html (<OBJID>) - возвращает html файл собранный из шаблона PAGETEMPLATE объекта <OBJID>
 - id(<KEY>) - номер объекта с заданным ключом    ```id(<KEYNAME>)=<id>```
 
 - ```inlist (<LISTVALUE>,<ELM>)``` проверяет присутствует ли ```<ELM>``` в списке ```<LISTVALUE>``` 

 - ```iscurrent(<PRMNAME>,<CGIPRMNAME>)``` - сравнивает значение параметра PRMNAME cо значением CGI-параметра CGIPRMNAME (умолчание iscurrent(_ID,1))

 - ```l(<quotted list>)``` - возвращает список quotted list в списочном контексте>

 - lowelms
 - lowlevel

 - ```lowlist(<UPPER ID>,<FILTERING EXPRESSION>)``` - список нижних объектов находящихся ниже объекта <UPPER ID>. Если задано ```<FILTERING EXPRESSION>``` то в список попадут только те объекты возвращающие 1 при вычислении этого выражения Пример:
``` lowlist(id(UPPERELEMENT),'p(FILTERINGFLAG)') ```
 
 - lrnd(<UPPER ID>) - случайный нижний объект находящийся ниже объекта <UPPER ID>
 - max(<ITEMIDS>,<EXPR>)  - находит максимальное значение <EXPR> среди всех объектов <ITEMIDS> 
 - maxobj
 - ```min(<ITEMIDS>,<EXPR>)```  - находит минимальное значение <EXPR> среди всех объектов <ITEMIDS> 

 - minobj
 - ```month(<UNIXTIME>)``` - возвращает время первого числа месяца от времени заданного в UNIXTIME, или текущего момента
 
 - now() - возвращает текущее время
 - ```p(<PRMNAME>,<OBJID>)``` - значение параметра, возможно использование мультипараметров (PRMNAME=p1;p2;...) и мультиобъектов (OBJID=ID1;ID2...)

 - page(<TEMPLATENAME>,<FIRSTPARAMVALUE>) - возвращает 1 если отображается страница /_<TEMPLATENAME> или /_<TEMPLATENAME>/<FIRSTPARAMVALUE>
 - plist
 - position
 - ```prm (<ID>)``` - возвращает имя параметра (pkey) ID, где ID номер объекта ассоциированного с данным параметром
 - prmtype
 - set (<ID>,<PRM>,<VALUE>) - установка значение параметра <PRM> объекта <ID> в <VALUE>
 - setv (<ID>,<PRM>,<VALUE>) - установка значения виртуального параметра <PRM> объекта <ID> в <VALUE>
 - ```splitprice(<NUMBER>)``` - возвращает число разделенное на тысячи 1000000 -> 1 000 000
 - sum (<ITEMIDS>,<EXPR>) - суммирует значение <EXPR> у всех объектов <ITEMIDS> 
 - today (синоним now())
 - ```ubackref (<UPPERID>,<PRM>,<CONDITION>,<ID>)``` обратная ссылка, список верхних объектов находящихся ниже UPPERID сыылающихся на объект ID в параметре PRM с выполняющимся условием CONDITION (если <UPPERID>=0 или не задан, возвращаются все объекты ссылающиеся параметром PRM на текущий

 - uobj (<LOWER ID>) - верхний объект к которому подцеплен текущий
 - up
 - urnd(<UPPER ID>) - случайный верхний объект находящийся на один уровень ниже <UPPER ID>