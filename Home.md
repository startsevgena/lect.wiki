
=Разметка для форматирования текста=
==Курсивный текст==
''Курсив''<br />
==Полужирный текст==
'''Полужирный'''<br />
==Полужирный курсив==
'''''Полужирный курсив'''''<br />
==Отключение вики-разметки==
<nowiki>без ''разметки''</nowiki><br /><br />
==Горизонтальная черта==
Текст до
----
Текст после
<br />
==Маркированный список==
* Начало каждой строки
* со звезды [[Wikipedia:asterisk|asterisk]] (*).
** Следующая звезда создаст следующий уровень вложенности
*** и еще более глубокий.
* Перенос строки <br /> не прерывает уровни вложенности.
*** Однако, если пропустить уровень - создастся пустое пространство.
Любое другое начало строки, кроме *, закончит создание списка

* сочетание маркированного списка
** с определением
::- определение
** создаёт пустое пространство

* сочетание маркированного списка
** с определением
*:- определение
** без пустого пространства

*маркированный список
:- определение
:* подстановка, которая не создаёт пустые
:* пространства после определения

==Нумерованный список==
# Начинайте каждую строку
# со [[Wikipedia:Number_sign|знака решётки]] (#)
##  Чем больше знаков решётки,
### Тем большим будет
### отступ.
# Перевод строки <br/> не нарушает отступов.
### Но переход через несколько отсупов создаёт пустое пространство.
# Пустые строки.

# end the list and start another.
Any other start also
ends the list.

==Список определений==
;item 1
: definition 1
;item 2
: definition 2-1
: definition 2-2


==Отступ текста==
: Single indent
:: Double indent
::::: Multiple indent

==Смесь различных типов списков==
# one
# two
#* two point one
#* two point two
# three
#; three item one
#: three def one
# four
#: four def one
#: this looks like a continuation
#: and is often used
#: instead <br />of <nowiki><br /></nowiki>
# five
## five sub 1
### five sub 1 sub 1
## five sub 2

==Преформатированный текст==
 Каждая строка начинается с пробела.
 Текст '''преформатирован''' и при этом
 '''''может''''' включать ''разметку''.

==Блоки преформатированного текста==
 <nowiki>Start with a space in the first column,
(before the <nowiki>).

Then your block format will be
    maintained.
 
This is good for copying in code blocks:

def function():
    """documentation string"""

    if True:
        print True
    else:
        print False</nowiki>
=Абзацы=
MediaWiki игнорирует однострочные разрывы. Чтобы начать новый абзац, оставьте пустую строку. Вы можете создать разрыв строки в абзаце с тегом HTML <code>&lt;br /></code>.

=Заголовки разных уровней=
== Уровень 2 ==

=== Уровень 3 ===

==== Уровень 4 ====

===== Уровень 5 =====

====== Уровень 6 ======

=Теги HTML=
==Вставка (Отображается как подчеркивание в большинстве браузеров)==
<ins>Inserted</ins>

или

<u>Underline</u>
==Удалено (отображается как зачёркивание в большинстве браузеров)==
<s>Зачёркнутый</s>

или

<del>Удалённый</del>
==Моноширинный текст==
<code>Исходный код</code>

или

<code>Моноширинный текст</code>
==Цитаты==
Текст до
<blockquote>Цитата</blockquote>
Текст после
==Комментарий==
<!-- Это комментарий -->
Комментарии видны только при редактировании.
==Полностью преформатированный текст==
<pre>Текст '''преформатирован''' и ''разметка'' '''''не применяется'''''</pre>
==Кастомизированный преформатированный текст==
<pre style="color: red">Text is '''preformatted''' 
with a style and 
''markups'' '''''cannot''''' be done
</pre>

==Default preformatted text has a CSS attribute (<code>white-space: pre-wrap;</code>) to wrap the text according to available width==
<pre>
This long sentence is used to demonstrate text wrapping. This additional sentence makes the text even longer. This additional sentence makes the text even longer.
</pre>
==Customized preformatted text with '''disabled''' text wrapping==
<pre style="white-space: pre;">
This long sentence is used to demonstrate text wrapping. This additional sentence makes the text even longer. This additional sentence makes the text even longer.
</pre>


=Вставка символов=
Symbols and other special characters not available on your keyboard can be inserted in a multitude of ways. Many [http://www.howtogeek.com/210824/how-to-quickly-type-special-characters-on-any-computer-smartphone-or-tablet/ Operating Systems and browsers] allow you to insert special characters through a menu option or Operating System panel. Additionally, you can use the WikiEditor or [[VisualEditor/Special characters|VisualEditor]] to insert them into the edit screen.

As a last resort, you can use a special sequence of characters. Those sequences are called HTML entities. For example, the following sequence (entity) '''&amp;rarr;''' when inserted will be shown as <ins>right arrow</ins> HTML symbol &rarr; and '''&amp;mdash;''' when inserted will be shown as an <ins>em dash</ins> HTML symbol &mdash;. 
----
{| class="wikitable" align=center width=100%
! colspan=32 | HTML symbol entities
|- align=center
| '''<span title="&amp;Aacute;">&Aacute;</span>
| '''<span title="&amp;aacute;">&aacute;</span>
| '''<span title="&amp;Acirc;">&Acirc;</span>
| '''<span title="&amp;acirc;">&acirc;</span>
| '''<span title="&amp;acute;">&acute;</span>
| '''<span title="&amp;AElig;">&AElig;</span>
| '''<span title="&amp;aelig;">&aelig;</span>
| '''<span title="&amp;Agrave;">&Agrave;</span>
| '''<span title="&amp;agrave;">&agrave;</span>
| '''<span title="&amp;alefsym;">&alefsym;</span>
| '''<span title="&amp;Alpha;">&Alpha;</span>
| '''<span title="&amp;alpha;">&alpha;</span>
| '''<span title="&amp;amp;">&amp;</span>
| '''<span title="&amp;and;">&and;</span>
| '''<span title="&amp;ang;">&ang;</span>
| '''<span title="&amp;Aring;">&Aring;</span>
| '''<span title="&amp;aring;">&aring;</span>
| '''<span title="&amp;asymp;">&asymp;</span>
| '''<span title="&amp;Atilde;">&Atilde;</span>
| '''<span title="&amp;atilde;">&atilde;</span>
| '''<span title="&amp;Auml;">&Auml;</span>
| '''<span title="&amp;auml;">&auml;</span>
| '''<span title="&amp;bdquo;">&bdquo;</span>
| '''<span title="&amp;Beta;">&Beta;</span>
| '''<span title="&amp;beta;">&beta;</span>
| '''<span title="&amp;brvbar;">&brvbar;</span>
| '''<span title="&amp;bull;">&bull;</span>
| '''<span title="&amp;cap;">&cap;</span>
| '''<span title="&amp;Ccedil;">&Ccedil;</span>
| '''<span title="&amp;ccedil;">&ccedil;</span>
| '''<span title="&amp;cedil;">&cedil;</span>
| '''<span title="&amp;cent;">&cent;</span>
|- align=center
| '''<span title="&amp;Chi;">&Chi;</span>
| '''<span title="&amp;chi;">&chi;</span>
| '''<span title="&amp;circ;">&circ;</span>
| '''<span title="&amp;clubs;">&clubs;</span>
| '''<span title="&amp;cong;">&cong;</span>
| '''<span title="&amp;copy;">&copy;</span>
| '''<span title="&amp;crarr;">&crarr;</span>
| '''<span title="&amp;cup;">&cup;</span>
| '''<span title="&amp;curren;">&curren;</span>
| '''<span title="&amp;dagger;">&dagger;</span>
| '''<span title="&amp;Dagger;">&Dagger;</span>
| '''<span title="&amp;darr;">&darr;</span>
| '''<span title="&amp;dArr;">&dArr;</span>
| '''<span title="&amp;deg;">&deg;</span>
| '''<span title="&amp;Delta;">&Delta;</span>
| '''<span title="&amp;delta;">&delta;</span>
| '''<span title="&amp;diams;">&diams;</span>
| '''<span title="&amp;divide;">&divide;</span>
| '''<span title="&amp;Eacute;">&Eacute;</span>
| '''<span title="&amp;eacute;">&eacute;</span>
| '''<span title="&amp;Ecirc;">&Ecirc;</span>
| '''<span title="&amp;ecirc;">&ecirc;</span>
| '''<span title="&amp;Egrave;">&Egrave;</span>
| '''<span title="&amp;egrave;">&egrave;</span>
| '''<span title="&amp;empty;">&empty;</span>
| '''<span title="&amp;emsp;">&emsp;</span>
| '''<span title="&amp;ensp;">&ensp;</span>
| '''<span title="&amp;Epsilon;">&Epsilon;</span>
| '''<span title="&amp;epsilon;">&epsilon;</span>
| '''<span title="&amp;equiv;">&equiv;</span>
| '''<span title="&amp;Eta;">&Eta;</span>
| '''<span title="&amp;eta;">&eta;</span>
|- align=center
| '''<span title="&amp;ETH;">&ETH;</span>
| '''<span title="&amp;eth;">&eth;</span>
| '''<span title="&amp;Euml;">&Euml;</span>
| '''<span title="&amp;euml;">&euml;</span>
| '''<span title="&amp;euro;">&euro;</span>
| '''<span title="&amp;exist;">&exist;</span>
| '''<span title="&amp;fnof;">&fnof;</span>
| '''<span title="&amp;forall;">&forall;</span>
| '''<span title="&amp;frac12;">&frac12;</span>
| '''<span title="&amp;frac14;">&frac14;</span>
| '''<span title="&amp;frac34;">&frac34;</span>
| '''<span title="&amp;frasl;">&frasl;</span>
| '''<span title="&amp;Gamma;">&Gamma;</span>
| '''<span title="&amp;gamma;">&gamma;</span>
| '''<span title="&amp;ge;">&ge;</span>
| '''<span title="&amp;gt;">&gt;</span>
| '''<span title="&amp;harr;">&harr;</span>
| '''<span title="&amp;hArr;">&hArr;</span>
| '''<span title="&amp;hearts;">&hearts;</span>
| '''<span title="&amp;hellip;">&hellip;</span>
| '''<span title="&amp;Iacute;">&Iacute;</span>
| '''<span title="&amp;iacute;">&iacute;</span>
| '''<span title="&amp;Icirc;">&Icirc;</span>
| '''<span title="&amp;icirc;">&icirc;</span>
| '''<span title="&amp;iexcl;">&iexcl;</span>
| '''<span title="&amp;Igrave;">&Igrave;</span>
| '''<span title="&amp;igrave;">&igrave;</span>
| '''<span title="&amp;image;">&image;</span>
| '''<span title="&amp;infin;">&infin;</span>
| '''<span title="&amp;int;">&int;</span>
| '''<span title="&amp;Iota;">&Iota;</span>
| '''<span title="&amp;iota;">&iota;</span>
|- align=center
| '''<span title="&amp;iquest;">&iquest;</span>
| '''<span title="&amp;isin;">&isin;</span>
| '''<span title="&amp;Iuml;">&Iuml;</span>
| '''<span title="&amp;iuml;">&iuml;</span>
| '''<span title="&amp;Kappa;">&Kappa;</span>
| '''<span title="&amp;kappa;">&kappa;</span>
| '''<span title="&amp;Lambda;">&Lambda;</span>
| '''<span title="&amp;lambda;">&lambda;</span>
| '''<span title="&amp;lang;">&lang;</span>
| '''<span title="&amp;laquo;">&laquo;</span>
| '''<span title="&amp;larr;">&larr;</span>
| '''<span title="&amp;lArr;">&lArr;</span>
| '''<span title="&amp;lceil;">&lceil;</span>
| '''<span title="&amp;ldquo;">&ldquo;</span>
| '''<span title="&amp;le;">&le;</span>
| '''<span title="&amp;lfloor;">&lfloor;</span>
| '''<span title="&amp;lowast;">&lowast;</span>
| '''<span title="&amp;loz;">&loz;</span>
| '''<span title="&amp;lrm;">&lrm;</span>
| '''<span title="&amp;lsaquo;">&lsaquo;</span>
| '''<span title="&amp;lsquo;">&lsquo;</span>
| '''<span title="&amp;lt;">&lt;</span>
| '''<span title="&amp;macr;">&macr;</span>
| '''<span title="&amp;mdash;">&mdash;</span>
| '''<span title="&amp;micro;">&micro;</span>
| '''<span title="&amp;middot;">&middot;</span>
| '''<span title="&amp;minus;">&minus;</span>
| '''<span title="&amp;Mu;">&Mu;</span>
| '''<span title="&amp;mu;">&mu;</span>
| '''<span title="&amp;nabla;">&nabla;</span>
| '''<span title="&amp;nbsp;">&nbsp;</span>
| '''<span title="&amp;ndash;">&ndash;</span>
|- align=center
| '''<span title="&amp;ne;">&ne;</span>
| '''<span title="&amp;ni;">&ni;</span>
| '''<span title="&amp;not;">&not;</span>
| '''<span title="&amp;notin;">&notin;</span>
| '''<span title="&amp;nsub;">&nsub;</span>
| '''<span title="&amp;Ntilde;">&Ntilde;</span>
| '''<span title="&amp;ntilde;">&ntilde;</span>
| '''<span title="&amp;Nu;">&Nu;</span>
| '''<span title="&amp;nu;">&nu;</span>
| '''<span title="&amp;Oacute;">&Oacute;</span>
| '''<span title="&amp;oacute;">&oacute;</span>
| '''<span title="&amp;Ocirc;">&Ocirc;</span>
| '''<span title="&amp;ocirc;">&ocirc;</span>
| '''<span title="&amp;OElig;">&OElig;</span>
| '''<span title="&amp;oelig;">&oelig;</span>
| '''<span title="&amp;Ograve;">&Ograve;</span>
| '''<span title="&amp;ograve;">&ograve;</span>
| '''<span title="&amp;oline;">&oline;</span>
| '''<span title="&amp;Omega;">&Omega;</span>
| '''<span title="&amp;omega;">&omega;</span>
| '''<span title="&amp;Omicron;">&Omicron;</span>
| '''<span title="&amp;omicron;">&omicron;</span>
| '''<span title="&amp;oplus;">&oplus;</span>
| '''<span title="&amp;or;">&or;</span>
| '''<span title="&amp;ordf;">&ordf;</span>
| '''<span title="&amp;ordm;">&ordm;</span>
| '''<span title="&amp;Oslash;">&Oslash;</span>
| '''<span title="&amp;oslash;">&oslash;</span>
| '''<span title="&amp;Otilde;">&Otilde;</span>
| '''<span title="&amp;otilde;">&otilde;</span>
| '''<span title="&amp;otimes;">&otimes;</span>
| '''<span title="&amp;Ouml;">&Ouml;</span>
|- align=center
| '''<span title="&amp;ouml;">&ouml;</span>
| '''<span title="&amp;para;">&para;</span>
| '''<span title="&amp;part;">&part;</span>
| '''<span title="&amp;permil;">&permil;</span>
| '''<span title="&amp;perp;">&perp;</span>
| '''<span title="&amp;Phi;">&Phi;</span>
| '''<span title="&amp;phi;">&phi;</span>
| '''<span title="&amp;Pi;">&Pi;</span>
| '''<span title="&amp;pi;">&pi;</span>
| '''<span title="&amp;piv;">&piv;</span>
| '''<span title="&amp;plusmn;">&plusmn;</span>
| '''<span title="&amp;pound;">&pound;</span>
| '''<span title="&amp;prime;">&prime;</span>
| '''<span title="&amp;Prime;">&Prime;</span>
| '''<span title="&amp;prod;">&prod;</span>
| '''<span title="&amp;prop;">&prop;</span>
| '''<span title="&amp;Psi;">&Psi;</span>
| '''<span title="&amp;psi;">&psi;</span>
| '''<span title="&amp;quot;">&quot;</span>
| '''<span title="&amp;radic;">&radic;</span>
| '''<span title="&amp;rang;">&rang;</span>
| '''<span title="&amp;raquo;">&raquo;</span>
| '''<span title="&amp;rarr;">&rarr;</span>
| '''<span title="&amp;rArr;">&rArr;</span>
| '''<span title="&amp;rceil;">&rceil;</span>
| '''<span title="&amp;rdquo;">&rdquo;</span>
| '''<span title="&amp;real;">&real;</span>
| '''<span title="&amp;reg;">&reg;</span>
| '''<span title="&amp;rfloor;">&rfloor;</span>
| '''<span title="&amp;Rho;">&Rho;</span>
| '''<span title="&amp;rho;">&rho;</span>
| '''<span title="&amp;rlm;">&rlm;</span>
|- align=center
| '''<span title="&amp;rsaquo;">&rsaquo;</span>
| '''<span title="&amp;rsquo;">&rsquo;</span>
| '''<span title="&amp;sbquo;">&sbquo;</span>
| '''<span title="&amp;Scaron;">&Scaron;</span>
| '''<span title="&amp;scaron;">&scaron;</span>
| '''<span title="&amp;sdot;">&sdot;</span>
| '''<span title="&amp;sect;">&sect;</span>
| '''<span title="&amp;shy;">&shy;</span>
| '''<span title="&amp;Sigma;">&Sigma;</span>
| '''<span title="&amp;sigma;">&sigma;</span>
| '''<span title="&amp;sigmaf;">&sigmaf;</span>
| '''<span title="&amp;sim;">&sim;</span>
| '''<span title="&amp;spades;">&spades;</span>
| '''<span title="&amp;sub;">&sub;</span>
| '''<span title="&amp;sube;">&sube;</span>
| '''<span title="&amp;sum;">&sum;</span>
| '''<span title="&amp;sup;">&sup;</span>
| '''<span title="&amp;sup1;">&sup1;</span>
| '''<span title="&amp;sup2;">&sup2;</span>
| '''<span title="&amp;sup3;">&sup3;</span>
| '''<span title="&amp;supe;">&supe;</span>
| '''<span title="&amp;szlig;">&szlig;</span>
| '''<span title="&amp;Tau;">&Tau;</span>
| '''<span title="&amp;tau;">&tau;</span>
| '''<span title="&amp;there4;">&there4;</span>
| '''<span title="&amp;Theta;">&Theta;</span>
| '''<span title="&amp;theta;">&theta;</span>
| '''<span title="&amp;thetasym;">&thetasym;</span>
| '''<span title="&amp;thinsp;">&thinsp;</span>
| '''<span title="&amp;THORN;">&THORN;</span>
| '''<span title="&amp;thorn;">&thorn;</span>
| '''<span title="&amp;tilde;">&tilde;</span>
|- align=center
| '''<span title="&amp;times;">&times;</span>
| '''<span title="&amp;trade;">&trade;</span>
| '''<span title="&amp;Uacute;">&Uacute;</span>
| '''<span title="&amp;uacute;">&uacute;</span>
| '''<span title="&amp;uarr;">&uarr;</span>
| '''<span title="&amp;uArr;">&uArr;</span>
| '''<span title="&amp;Ucirc;">&Ucirc;</span>
| '''<span title="&amp;ucirc;">&ucirc;</span>
| '''<span title="&amp;Ugrave;">&Ugrave;</span>
| '''<span title="&amp;ugrave;">&ugrave;</span>
| '''<span title="&amp;uml;">&uml;</span>
| '''<span title="&amp;upsih;">&upsih;</span>
| '''<span title="&amp;Upsilon;">&Upsilon;</span>
| '''<span title="&amp;upsilon;">&upsilon;</span>
| '''<span title="&amp;Uuml;">&Uuml;</span>
| '''<span title="&amp;uuml;">&uuml;</span>
| '''<span title="&amp;weierp;">&weierp;</span>
| '''<span title="&amp;Xi;">&Xi;</span>
| '''<span title="&amp;xi;">&xi;</span>
| '''<span title="&amp;Yacute;">&Yacute;</span>
| '''<span title="&amp;yacute;">&yacute;</span>
| '''<span title="&amp;yen;">&yen;</span>
| '''<span title="&amp;yuml;">&yuml;</span>
| '''<span title="&amp;Yuml;">&Yuml;</span>
| '''<span title="&amp;Zeta;">&Zeta;</span>
| '''<span title="&amp;zeta;">&zeta;</span>
| '''<span title="&amp;zwj;">&zwj;</span>
| '''<span title="&amp;zwnj;">&zwnj;</span>'''
|}

= Ссылки =
Нумерованная ссылка: [https://www.facebook.com/groups/530724050768962/learning_content/?filter=619535465166520] <br>
Ссылка на почту: [mailto:info@example.org пример] <br>

= Таблицы =
== Простейшая таблица ==
{|
|Один
|Один
|-
|Два
|Два
|-
|Три
|Три 
|}

== Таблица с заголовками ==
{|
! style="text-align:left;"| Товар
! Количество
! Цена
|-
| Апельсин
|10
|7.00
|-
| Хлеб
|4
|3.00
|-
|Масло
|1
|5.00
|-
!Всего
|
|15.00
|}

== Таблица wikitable ==
{| class="wikitable"
|+Еда
|-
|Апельсин
|Яблоко
|-
|Хлеб
|Пирог
|-
|Масло
|Мороженое 
|}

== Таблица wikitable с элементами colspan и rowspan ==
{| class="wikitable"
!colspan="6"|Список покупок
|-
|rowspan="2"|Хлеб & Масло
|Пирог
|Пирожки
|Еще что-то
|colspan="2"|Круассан
|-
|Сыр
|colspan="2"|Мороженое
|Масло
|Йогурт
|}

== Таблица с атрибутом (зеленый текст) ==
{| class="wikitable" style="text-align: center; color: green;"
|Апельсин
|Яблоко
|12,333.00
|-
|Хлеб
|Пирог
|500.00
|-
|Масло
|Мороженое
|1.00
|}

== Таблица с атрибутом на строке (зеленый текст) ==
{| class="wikitable"
| Апельсин
| Яблоко
| style="text-align:right;"| 12,333.00
|-
| Хлеб
| Пирог
| style="text-align:right;"| 500.00
|- style="font-style: italic; color: green;"
| Масло
| Мороженое
| style="text-align:right;"| 1.00
|}

== Таблица с границей в 1 пиксель ==
{| border="1" style="border-collapse:collapse"
| Апельсин
| Яблоко
|-
| Хлеб
| Пирог
|}

== Таблица с границей в 30 пикселей ==
{|style="border-style: solid; border-width: 30px"
|
Привет!
|}

== Таблица  с разными границами ==
{|style="border-style: solid; border-width: 10px 20px 100px 1px"
|
Привет!
|}

== Таблица с атрибутом HTML ==
Зеленый текст, пожелтевший фон:
{| class="wikitable" style="color:green; background-color:#ffffcc;" cellpadding="10"
|Апельсин
|Яблоко
|-
|Хлеб
|Пирог
|-
|Масло
|Мороженое 
|}

== Таблица с разной шириной столбцов ==
{| style="color: black; background-color: #ffffcc; width: 85%;"
| colspan="2" | Столбец шириной в 85% от доступного
|-
| style="width: 30%; background-color: white;"|
'''Столбец шириной в 30% от 85% от ширины экрана'''
| style="width: 70%; background-color: orange;"|
'''Столбец шириной в 70% от 85% от ширины экрана'''
|}

== Таблица по центру страницы ==
{| class="wikitable" style="margin: auto;"
| Апельсин
| Яблоко
|-
| Хлеб
| Пирог
|-
| Масло
| Мороженое 
|}

== Таблица в правой части страницы ==
{| class="wikitable" style="margin-left: auto; margin-right: 0px;"
| Апельсин
| Яблоко
|-
| Хлеб
| Пирог
|-
| Масло
| Мороженое 
|}

== Таблица с текстом в разных частях клеток ==
{| class="wikitable"
|- style="vertical-align:top;"
| style="height:100px; width:100px; text-align:left;" | A
| style="height:100px; width:100px; text-align:center;" | B
| style="height:100px; width:100px; text-align:right;" | C
|- style="vertical-align:middle;"
| style="height:100px; width:100px; text-align:left;" | D
| style="height:100px; width:100px; text-align:center;" | E
| style="height:100px; width:100px; text-align:right;" | F
|- style="vertical-align:bottom;"
| style="height:100px; width:100px; text-align:left;" | G
| style="height:100px; width:100px; text-align:center;" | H
| style="height:100px; width:100px; text-align:right;" | I
|}
= Изображение =

== Базовая вставка изображений ==
... Этот парень 
[[File:Minecraft.png|Боец и ЛАМА]]
невероятно крут ...

== Вставка изображений в рамке == 
Большое изображение справа будет
[[File:Minecraft.png|frame|Боец и его бойцовая ЛАМА]]



в рамке

== Вставка изображений определенного размера (50 пикс.) ==
[[File:Minecra![картинка](http://asu.ugatu.ac.ru/_themes/blue/images/left_logo_asu2.gif)ft.png|50px]]

== Галерея изображений ==
<gallery widths=60px heights=60px perrow=7 caption="Крутые парни">
File:Minecraft.png
File:Minecraft 1.png
File:Minecraft.png
File:Minecraft 1.png
File:Minecraft.png
File:Minecraft 1.png
File:Minecraft.png
File:Minecraft 1.png
File:Minecraft.png
</gallery>

== Ряд изображений разного размера под ширину экрана ==
[[File:Minecraft.png|220px]]
[[File:Minecraft.png|100px]]
[[File:Minecraft 1.png|150px]]
[[File:Minecraft.png|250px]]
[[File:Minecraft 1.png|200px]]
[[File:Minecraft.png|50px]]
[[File:Minecraft 1.png|220px]]
[[File:Minecraft.png|175px]]

= Пример кода =

<source lang=php>
 /* private */ $wgDefaultUserOptionsEn = array(
        ...
        'searchlimit'  => 200,
        ...
 )
</source>
