> **lang** {, **lang**} {(**dialect**)} {[PreComment](https://github.com/obelyaev/abaevdict/wiki/EL:PreComment)} [form](https://github.com/obelyaev/abaevdict/wiki/EL:form) {, [form](https://github.com/obelyaev/abaevdict/wiki/EL:form)} {[PostComment](https://github.com/obelyaev/abaevdict/wiki/EL:PostComment)}

Элемент для ссылок на примеры (чаще всего отдельные слова) из других языков. Язык (один или более) выбирается из закрытого списка (доступ к нему во вкладке `Attributes (F2)`). Для одного языка может быть приведено несколько форм, они записываются как элементы типа [form](https://github.com/obelyaev/abaevdict/wiki/EL:form) внутри одного элемента [cit](https://github.com/obelyaev/abaevdict/wiki/EL:cit).

# Поля
> **lang** = …

Язык из закрытого списка. В базу сейчас включены все языки из предисловия к словарю Абаева. Если понадобятся новые, можно будет их добавить.

> **dialect** = …

Диалект из закрытого списка (отмечается у Абаева в скобках). Добавляются по мере их обнаружения в тексте словаря.