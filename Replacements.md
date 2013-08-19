 - _id:<OBJKEY>_  заменяется на id объекта с ключом <OBJKEY>
 - _cml:<PRMKEY>_  заменяется на значение параметра <PRMKEY> текущего объекта
 - _vcml:<PRMKEY>_  заменяется на значение виртуального (в рамках открытой страницы) параметра <PRMKEY> текущего объекта
 - _prm:<CGIPARAMNAME>_ - заменяется на значение cgi параметра <CGIPARAMANME>
 - _cgi:<CGIPARAMANME>_ - заменяется на значение cgi параметра <CGIPARAMANME>
 - _prm:!<CGIPARAMNAME>_ - заменяется на 1 при отсутсвии параметра <CGIPARAMANME>
 - _cgi:!<CGIPARAMANME>_ - заменяется на 1 при отсутсвии параметра <CGIPARAMANME>

 - _var:<VARNAME>_
 - _svar:<SETVARNAME>_
 - _env:<ENVVARNAME>_ - заменяется на занчение переменной окружения
 (переменная dev используется для включения режима отладки)


 - _LISTINDEX  - значение итератора в цикле
 - _ITERATOR   - значение итератора в цикле
 - _CONTAINERINDEX 
 - _PARENT
 - _SELF


если в теге нужен атрибут который спецаильно переопределен, например id, то для проброса 
используется префикс атрибута html:
{code}
<cml:img htmlid='SOMEID'/> ---> <img id='SOMEID'/>
{code}