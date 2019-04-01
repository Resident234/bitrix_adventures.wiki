<div class="feed-post-text-block-inner-inner" id="blog_post_body_28607">Имеется такой кейс.<br>Компонент news.list выводит список новостей из инфоблока. Внешний вид стандартный - ссылка на детальную, дата публикации, изображение, текст анонса. &nbsp;Компонент news.detail - это детальная новости. <br>Нужно сделать следующее: если пользователь заходил на детальную новости, то у этой новости в списке выводить не ссылку, а просто название. Т.е. второй раз пользователя на детальную не пускать (ну если будет прямой заход, то ничего страшного).<br><br>Задача подразделяется на две подзадачи:<br>1) Обработка захода пользователя на детальную новости.<br>2) Показ пользователю списка новостей.<br><br>Пользователь может быть как авторизованным, так и гостем.<br><br>В переменной $_SESSION['viewed_news'] будут лежать id просмотренных новостей.<br>1) component_epilog у news.detail. В него ложим код, который добавляет в $_SESSION['viewed_news'] id текущей новости. Если в component_epilog $arResult["ID"] не доступна (что наврятли, $arResult["ID"] по умолчанию сохранён в кэше), то протянуть её туда через SetResultCacheKeys<br>2) Тут сложнее. <br>Варианты:<br>1. Скормить $_SESSION['viewed_news'] как параметр компоненту news.list . С точки зрения трудозатрат это самый простой вариант, но кэш компонента рискует опухнуть до космических размеров.<br>2. В component_epilog у news.list достать из $_SESSION['viewed_news'] id -шники и чисто средствами js повырубать нужные ссылки. Очень некрасивый вариант, но рабочим может быть.<br>3. В component_epilog делать ajax запрос специально подготовленному скрипту, который будет выдавать нам html код блока со списком новостей с неактивными где нужно ссылками и заменять содержимое блока этим куском. Такой же корявый вариант, как и предыдущий.<br>4. Разбить список новостей на части следующим образом: каждый блок с новостью выводится компонентом типа news.detail , на вход компонент будет принимать ID новости, ID инфоблока и прочие необходимые параметры и + &nbsp;статус новости для текущего пользователя (просмотрено или не просмотрено). У news.detail кэширование будет включено, а в самом news.list кэширование можно отрубить. Этот вариант меня тоже немножко коробит, но я чувствую, что здесь истина где-то рядом.<br>Кстати, что-то подобное реализовано у blog.new_posts.list . У него в шаблоне вызывается rating.vote , ему из blog.new_posts.list &nbsp;скармливаются нужные параметры. В blog.new_posts.list работает обычный тегированный CPHPCache , который зависит от $arParams , id группы текущего пользователя и ещё пары доп. параметров. Но мне пока не совсем понятно, как это увязано в кэшированием в blog.new_posts.list . <br><br><br><br></div>


<div class="feed-com-text-inner-inner" id="record-BLOG_28607-107687-text"><div>Итоговое решение:<br>1) news.detail - в component_epilog.php ложим :<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>HelperSession::addToSession($arResult["ID"], "viewed_news");</pre></td></tr></tbody></table></div>добавляем id просмотренной новости в сессию<br><br>2) news.list - result_modifier.php :<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$this-&gt;__component-&gt;setResultCacheKeys(
&nbsp;&nbsp;&nbsp;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'ITEMS',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'NAV_STRING'
&nbsp;&nbsp;&nbsp;&nbsp;)
);</pre></td></tr></tbody></table></div>протягиваем переменные, которые нам понадобятся в component_epilog этого же компонента:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>&nbsp;&nbsp; &lt;div class="news-wrap__list ajax-list"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? foreach ($arResult["ITEMS"] as $arItem): ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;AddEditAction($arItem['ID'], $arItem['EDIT_LINK'],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CIBlock::GetArrayByID($arItem["IBLOCK_ID"], "ELEMENT_EDIT"));
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this-&gt;AddDeleteAction($arItem['ID'], $arItem['DELETE_LINK'],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CIBlock::GetArrayByID($arItem["IBLOCK_ID"], "ELEMENT_DELETE"),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;array("CONFIRM" =&gt; GetMessage('CT_BNL_ELEMENT_DELETE_CONFIRM')));

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$img = CFile::ResizeImageGet($arItem['PREVIEW_PICTURE'], array('width' =&gt; 375, 'height' =&gt; 370),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BX_RESIZE_IMAGE_EXACT);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;div class="news-wrap__item js-news-wrap__item ajax-item"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; id="&lt;?= $this-&gt;GetEditAreaId($arItem['ID']); ?&gt;"&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? if(HelperSession::inSession($arItem['ID'], "viewed_news")){ ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? include("viewed_new_template.php"); ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? }else{ ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? include("viewed_new.php"); ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? } ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&lt;? endforeach; ?&gt;
&nbsp;&nbsp;&nbsp;&nbsp;&lt;/div&gt;
&lt;?= $arResult['NAV_STRING'] ?&gt;</pre></td></tr></tbody></table></div>ключевой момент: в component_epilog компонента news.list перенесено всё представление из template.php . template.php остаётся полностью голый.<br><br>Таким образом проверка наличия id новости в сессии производится на каждом хите, независимо от настроек кэширования компонента.<br><br>А это полный код вспомогательного класса для работы с сессией:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>class HelperSession
{

&nbsp;&nbsp;&nbsp;&nbsp;public static function addToSession($value, $key)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(isset($_SESSION[$key])){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(!in_array($value, $_SESSION[$key])){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$_SESSION[$key][] = $value;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$_SESSION[$key] = array($value);
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return false;

&nbsp;&nbsp;&nbsp;&nbsp;}

&nbsp;&nbsp;&nbsp;&nbsp;public static function inSession($value, $key)
&nbsp;&nbsp;&nbsp;&nbsp;{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(isset($_SESSION[$key])){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(!in_array($value, $_SESSION[$key])){
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return true;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return false;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}else{
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return false;
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}
&nbsp;&nbsp;&nbsp;&nbsp;}

}</pre></td></tr></tbody></table></div><br>Дополнительно: ключ "viewed_news" можно вынести в $arParams компонента. Т.е. завести для комплексного компонента параметр, например, "KEY_IN_SESSION", протянуть этот параметр в news.detail и news.list и вызывать метод уже вот так :<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>HelperSession::inSession($arItem['ID'], $arParams["KEY_IN_SESSION"])</pre></td></tr></tbody></table></div></div></div>