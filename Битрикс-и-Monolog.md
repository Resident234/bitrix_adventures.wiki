<div class="feed-post-text-block-inner-inner" id="blog_post_body_29017">Доброго дня.<br>Здесь будет приведена небольшая шпаргалка по использованию monolog и monolog-adapter в Битриксе.<br><br>monolog-adapter: <br>Конфиги вынесены за пределы логики и располагаются в bitrix/.settings.php Логер feedback будет писать данные в журнал событий.<br><br><img src="https://lh3.googleusercontent.com/MV2X0wS8lsUBqIftjxnRM17ESb28The83jrkpu7BgHL3POFU-3JOpy4w1iRZThuZZqATBJCA-ZhPVWT2LKJLmnDzuiN8H0FuSgt4RtX80ilhTuKzQuKA4Qs123X2MtjTLwYhqOJKTOc" border="0" width="488" height="452" data-bx-image="https://lh3.googleusercontent.com/MV2X0wS8lsUBqIftjxnRM17ESb28The83jrkpu7BgHL3POFU-3JOpy4w1iRZThuZZqATBJCA-ZhPVWT2LKJLmnDzuiN8H0FuSgt4RtX80ilhTuKzQuKA4Qs123X2MtjTLwYhqOJKTOc" data-bx-onload="Y"><br><img src="https://lh3.googleusercontent.com/Tyrnkz_l9qWn4TVazcSYVEMRhI9SZf1tz9dC6b5c-RKhPdlY5y42hSpML1v3fS-792nVnJgPniAZpCZdXbCrsiRxYXjSvf-BZEsk8Jui0tGUyMvdbbeCTxos8Uo1zLwyfceC3bkEqNo" border="0" width="457" height="116" data-bx-image="https://lh3.googleusercontent.com/Tyrnkz_l9qWn4TVazcSYVEMRhI9SZf1tz9dC6b5c-RKhPdlY5y42hSpML1v3fS-792nVnJgPniAZpCZdXbCrsiRxYXjSvf-BZEsk8Jui0tGUyMvdbbeCTxos8Uo1zLwyfceC3bkEqNo" data-bx-onload="Y"><img src="https://lh5.googleusercontent.com/TlI57uhG16eR5Z3c8872Z2GgHVmOr-JNWQiDu9lJAZAizZqIhPjQmkM3j7A-9fox9cFdUh4n3FjInNcu_vRblCsneRzGUCkSArSAnI3rVoyul_cSUi_M05xDqTHDbr00cdWQD7EvjLg" border="0" width="800" height="394" data-bx-image="https://lh5.googleusercontent.com/TlI57uhG16eR5Z3c8872Z2GgHVmOr-JNWQiDu9lJAZAizZqIhPjQmkM3j7A-9fox9cFdUh4n3FjInNcu_vRblCsneRzGUCkSArSAnI3rVoyul_cSUi_M05xDqTHDbr00cdWQD7EvjLg" data-bx-onload="Y"><br><br><br>Теперь кратка справка о самом monolog<br><br>Уровни:<br><p>DEBUG </p><p>INFO</p><p>NOTICE</p><p>WARNING</p><p>ERROR</p><p>CRITICAL</p><p>ALERT</p><p>EMERGENCY</p>- в этом списке они расположены по возрастанию важности.<br><br><br>Каналы:<br><p></p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$loggerMonolog = new Logger('logger');$loggerToSlack = new Logger('loggerToSlack');$loggerFormatted = new Logger('loggerFormatted');</pre></td></tr></tbody></table></div><br><br>Хандлеры:<br><p>StreamHandler - логирование в файл</p><p></p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$loggerMonolog = new Logger('logger');$loggerMonolog-&gt;pushHandler(new StreamHandler($_SERVER["DOCUMENT_ROOT"] . '/loggerToFile.log', Logger::INFO));$loggerMonolog-&gt;addWarning('test logs');$loggerMonolog-&gt;warning('warning text example');$loggerMonolog-&gt;error('error text example');$loggerMonolog-&gt;error('error text', array('session' =&gt; $_SESSION));$loggerMonolog-&gt;info('info text example');$loggerMonolog-&gt;addInfo('new message', array('session' =&gt; $_SESSION));</pre></td></tr></tbody></table></div><img src="https://lh4.googleusercontent.com/9hxZQ_YAUdhGE9iiFLg0vwoafG2syyS0PIPkcFIDQIpa40l9_KvBU0p9ZsnQBDiiOup6lExccUevg7dfYWx7FaF4LuzJeef9NUoizgh_iKkTEkmyBCszAdCO7dmjaAIDQE-CiCNqoVA" border="0" width="800" height="377" data-bx-image="https://lh4.googleusercontent.com/9hxZQ_YAUdhGE9iiFLg0vwoafG2syyS0PIPkcFIDQIpa40l9_KvBU0p9ZsnQBDiiOup6lExccUevg7dfYWx7FaF4LuzJeef9NUoizgh_iKkTEkmyBCszAdCO7dmjaAIDQE-CiCNqoVA" data-bx-onload="Y"><br><br><br>RotatingFileHandler<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$handlerInfoStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/info.log', 0, Logger::INFO);
$handlerWarningStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/warning.log', 0, Logger::WARNING);
$handlerErrorStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/error.log', 0, Logger::ERROR);
$handlerInfoStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
$handlerWarningStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
$handlerErrorStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
$loggerMonolog-&gt;pushHandler($handlerInfoStream);
$loggerMonolog-&gt;pushHandler($handlerWarningStream);
$loggerMonolog-&gt;pushHandler($handlerErrorStream);

</pre></td></tr></tbody></table></div><img src="https://lh3.googleusercontent.com/qt3c5LLLVmbrPs0_XL-tWSycFVmWpcdE2XENw5uFRvFmh9DKsoGA8CGp22aLPJ38D0m-xq8KsmhKlttCbvAOeerHdjO_pjJbs00w0NFPpCdrN0X8WY0VhBGmtqpf_cMEg7BZPr3Zrc4" border="0" width="314" height="234" data-bx-image="https://lh3.googleusercontent.com/qt3c5LLLVmbrPs0_XL-tWSycFVmWpcdE2XENw5uFRvFmh9DKsoGA8CGp22aLPJ38D0m-xq8KsmhKlttCbvAOeerHdjO_pjJbs00w0NFPpCdrN0X8WY0VhBGmtqpf_cMEg7BZPr3Zrc4" data-bx-onload="Y"><br><br><br><br><p>NativeMailerHandler</p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$handlerMail = new NativeMailerHandler('root@localhost.com', "monolog", COption::GetOptionString('main', 'email_from'), Logger::INFO);
$handlerMail-&gt;setFormatter(new HtmlFormatter());
$handlerMail-&gt;setContentType('text/html');
$loggerMonolog-&gt;pushHandler($handlerMail);


</pre></td></tr></tbody></table></div><img src="https://lh6.googleusercontent.com/GnOGnM6oqBN2UiTCgsmax_cwlsZRxWz0bciVqL2dlpksbDkUcqIuykrt90GTVB5nUiayVCfKXilBIYo_fCtAQoHcU_UzSqewWr8x3LDUMkFfC0WU4KyWHSP0DaNeoBs9ohSA5X5Z_TQ" border="0" width="655" height="721" data-bx-image="https://lh6.googleusercontent.com/GnOGnM6oqBN2UiTCgsmax_cwlsZRxWz0bciVqL2dlpksbDkUcqIuykrt90GTVB5nUiayVCfKXilBIYo_fCtAQoHcU_UzSqewWr8x3LDUMkFfC0WU4KyWHSP0DaNeoBs9ohSA5X5Z_TQ" data-bx-onload="Y"><br><br><br><p>SlackWebhookHandler</p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$handlerSlack = new SlackWebhookHandler("https://hooks.slack.com/services/T04NB7T81/BAC35BJT1/95pr8ZlfbvhXH1o******, null, null, true, "sunglasses", false, false, Logger::INFO);
$loggerToSlack-&gt;warning('warning text example to slack &lt;!everyone&gt;');$loggerToSlack-&gt;info(json_encode(array('session' =&gt; $_SESSION)));
</pre></td></tr></tbody></table></div><img src="https://lh6.googleusercontent.com/DjcKSUSdAYOiIA_KQqrOnkd3KGVkczHSFpuQnxSeg2LKG4SWnfGKxpkQszDykeWuxcEC0ct9_UhHYhnim3m22NdpGRbV6Wqe2tScIObtmzGciPysGpXqeEUfHNfnAzcxPLd4fYeKpwI" border="0" width="800" height="552" data-bx-image="https://lh6.googleusercontent.com/DjcKSUSdAYOiIA_KQqrOnkd3KGVkczHSFpuQnxSeg2LKG4SWnfGKxpkQszDykeWuxcEC0ct9_UhHYhnim3m22NdpGRbV6Wqe2tScIObtmzGciPysGpXqeEUfHNfnAzcxPLd4fYeKpwI" data-bx-onload="Y"><br><p>Первый параметр - это webhookUrl</p><img src="https://lh6.googleusercontent.com/_OY8J4c_fac2Btxc69KqQ20gQsx6RlCnQ5r8Nzigy-nyGJ8SZq058NiB4MTKSQbOZGaAqBZu94QVHymWVPUUI33XnDEjiBkEDeM_0zX_neqlHKxV8XFpgut6skIJUxMEUZp7dk7XYKU" border="0" width="761" height="546" data-bx-image="https://lh6.googleusercontent.com/_OY8J4c_fac2Btxc69KqQ20gQsx6RlCnQ5r8Nzigy-nyGJ8SZq058NiB4MTKSQbOZGaAqBZu94QVHymWVPUUI33XnDEjiBkEDeM_0zX_neqlHKxV8XFpgut6skIJUxMEUZp7dk7XYKU" data-bx-onload="Y"><br><br><br><br>RollbarHandler<br><p>для работы с Rollbаr ставим пакет "rollbar/rollbar": "^1" </p><p>RollbarHandler используем именно из этого пакета, т.к RollbarHandler из пакета monolog на данный момент устаревший. подробнее: <noindex><a href="https://packagist.org/packages/rollbar/rollbar" target="_blank" rel="nofollow">https://packagist.org/packages/rollbar/rollbar</a></noindex> глава “Using Monolog”</p><p></p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>//use Monolog\Handler\RollbarHandler; 
use Rollbar\Rollbar;
use Rollbar\Payload\Level;
use Rollbar\Monolog\Handler\RollbarHandler;

Rollbar::init(
</pre></td></tr></tbody></table></div><p> </p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>&nbsp;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 'access_token' =&gt; '5a7e9c4897f341e3abc1********',&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 'environment' =&gt; 'development'&nbsp;&nbsp; ));$loggerMonolog-&gt;pushHandler(new RollbarHandler(Rollbar::logger(), Logger::INFO));</pre></td></tr></tbody></table></div><img src="https://lh4.googleusercontent.com/IiXrYVRRrCZh7kte0TDJIqiVbMDbnaewabqBl-bOlyDwrXLQflZ-8USJaH1CRLCPZOZ--ryZph23ofgqn7X2QotS0bjbjo9id-Oavo0GKocrpCIte75-27IV5Gxe8ZRJgngB7C3lZbU" border="0" width="800" height="570" data-bx-image="https://lh4.googleusercontent.com/IiXrYVRRrCZh7kte0TDJIqiVbMDbnaewabqBl-bOlyDwrXLQflZ-8USJaH1CRLCPZOZ--ryZph23ofgqn7X2QotS0bjbjo9id-Oavo0GKocrpCIte75-27IV5Gxe8ZRJgngB7C3lZbU" data-bx-onload="Y"><br><img src="https://lh4.googleusercontent.com/2NrdRomCJyBL4c7sNp79GSabhd5XzSrjwMOEIoqeAAawHRu2c1893Xa_2YY69siuwmIFkJbldVenTnbyo9JYb5gydp7p8j76L_xks4Tq2secHnAEPZOHEs08gh6RbsekvnEXxH-rA1w" border="0" width="800" height="125" data-bx-image="https://lh4.googleusercontent.com/2NrdRomCJyBL4c7sNp79GSabhd5XzSrjwMOEIoqeAAawHRu2c1893Xa_2YY69siuwmIFkJbldVenTnbyo9JYb5gydp7p8j76L_xks4Tq2secHnAEPZOHEs08gh6RbsekvnEXxH-rA1w" data-bx-onload="Y"><br><br><br><br><p>BrowserConsoleHandler</p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$loggerMonolog-&gt;pushHandler(new BrowserConsoleHandler());

</pre></td></tr></tbody></table></div><img src="https://lh5.googleusercontent.com/LHBqRQTc8wMzhKcQ9csIbel1st-f3wffN6LT6hmcp68m65cuaM3dMDBfMumqtLcKmJ-LAVgzGHe9GKlbmjjFLUC35A2Tl-9pY6I6ClTQBgsfLL1d1yDgeqTz4yQQ0sbW9ZV0tH2Wp48" border="0" width="800" height="361" data-bx-image="https://lh5.googleusercontent.com/LHBqRQTc8wMzhKcQ9csIbel1st-f3wffN6LT6hmcp68m65cuaM3dMDBfMumqtLcKmJ-LAVgzGHe9GKlbmjjFLUC35A2Tl-9pY6I6ClTQBgsfLL1d1yDgeqTz4yQQ0sbW9ZV0tH2Wp48" data-bx-onload="Y"><br><br><br><br>Форматтеры:<br><br><p>LineFormatter - запись лога представляет из себя строку</p><p>HtmlFormatter - записи форматируются в удобную для чтения html таблицу, обычно используется при отправке лога на e-mail</p><p>JsonFormatter - запись преобразуется в json-строку</p>Процессоры:<br><br><p>IntrospectionProcessor - добавляет информацию о текущей строке/файле/классе/методе, в которых производится запись в лог</p><p>WebProcessor - добавляет в лог текущие url, метод запроса и ip клиента</p><p>MemoryUsageProcessor - добавляет в лог сведения о текущем использовании памяти</p><p></p><p></p><p>Один из возможных вариантов применения monolog:</p><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$user = new CUser;
$userID = $user-&gt;Add($arFields);
if (!$userID){
&nbsp;&nbsp;$loggerMonolog = new Logger('loggerErrorUserRegistration');
&nbsp;&nbsp;$loggerMonolog-&gt;pushHandler(new StreamHandler($_SERVER["DOCUMENT_ROOT"] . '/loggerErrorUserRegistration.log', Logger::ALERT));
&nbsp;&nbsp;$handlerMail = new NativeMailerHandler('root@localhost.com', "monolog", COption::GetOptionString('main', 'email_from'), Logger::ALERT);
&nbsp;&nbsp;$handlerMail-&gt;setFormatter(new HtmlFormatter());
&nbsp;&nbsp;$handlerMail-&gt;setContentType('text/html');
&nbsp;&nbsp;$loggerMonolog-&gt;pushHandler($handlerMail);
&nbsp;&nbsp;$handlerSlack = new SlackWebhookHandler("https://hooks.slack.com/services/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”, null, null, true, false, false, false, 
Logger::ALERT);
&nbsp;&nbsp;$loggerToSlack = new Logger('loggerToSlack');
&nbsp;&nbsp;$loggerToSlack-&gt;pushHandler($handlerSlack);
&nbsp;&nbsp;loggerToSlack-&gt;setProcessor(new IntrospectionProcessor(Logger::ALERT));
&nbsp;&nbsp;$loggerMonolog-&gt;alert('error registration user');
&nbsp;&nbsp;$loggerToSlack-&gt;alert('error registration user &lt;!everyone&gt;');
}

</pre></td></tr></tbody></table></div><br><br>Ссылки:<br><noindex><a href="https://github.com/Seldaek/monolog" target="_blank" rel="nofollow">https://github.com/Seldaek/monolog</a></noindex><br><noindex><a href="https://github.com/bitrix-expert/monolog-adapter" target="_blank" rel="nofollow">https://github.com/bitrix-expert/monolog-adapter</a></noindex><br><br><br>Полный код для примера:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\BrowserConsoleHandler;
use Monolog\Formatter\LineFormatter;
use Monolog\Formatter\HtmlFormatter;
use Monolog\Formatter\ScalarFormatter;
use Monolog\Formatter\JsonFormatter;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Handler\NativeMailerHandler;
use Monolog\Handler\SlackWebhookHandler;
use Monolog\Handler\LogglyHandler;
//use Monolog\Handler\RollbarHandler;
use Rollbar\Rollbar;
use Rollbar\Payload\Level;
use Rollbar\Monolog\Handler\RollbarHandler;

$loggerBitrix = \Monolog\Registry::getInstance('debug');
$loggerBitrix-&gt;info('Debug session', array(&nbsp;&nbsp;&nbsp;&nbsp;'item_id' =&gt; 0,&nbsp;&nbsp;&nbsp;&nbsp;'Data' =&gt; $_SESSION));
$loggerApp = \Monolog\Registry::getInstance('app');
$loggerApp-&gt;info('info text example');
$loggerMonolog = new Logger('logger');
$loggerMonolog-&gt;pushHandler(new StreamHandler($_SERVER["DOCUMENT_ROOT"] . '/loggerToFile.log', Logger::INFO));
$loggerMonolog-&gt;pushHandler(new BrowserConsoleHandler());

$handlerInfoStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/info.log', 0, Logger::INFO);
$handlerWarningStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/warning.log', 0, Logger::WARNING);
$handlerErrorStream = new RotatingFileHandler($_SERVER["DOCUMENT_ROOT"] . '/logs/error.log', 0, Logger::ERROR);
$handlerInfoStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
$handlerWarningStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
$handlerErrorStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');

$loggerMonolog-&gt;pushHandler($handlerInfoStream);
$loggerMonolog-&gt;pushHandler($handlerWarningStream);
$loggerMonolog-&gt;pushHandler($handlerErrorStream);

$handlerMail = new NativeMailerHandler('root@localhost.com', "monolog", COption::GetOptionString('main', 'email_from'), Logger::INFO);
$handlerMail-&gt;setFormatter(new HtmlFormatter());
$handlerMail-&gt;setContentType('text/html');

$loggerMonolog-&gt;pushHandler($handlerMail);
$handlerSlack = new SlackWebhookHandler("https://hooks.slack.com/services/T04NB7T81/BAC35BJT1/95pr8ZlfbvhX********",&nbsp;&nbsp;&nbsp;&nbsp;null, null, true, "sunglasses", false, 
false, Logger::INFO);
$loggerToSlack = new Logger('loggerToSlack');
$loggerMonolog-&gt;pushHandler($handlerSlack);
$loggerToSlack-&gt;pushHandler($handlerSlack);
$loggerMonolog-&gt;pushHandler(new LogglyHandler('70997a00-a48f-4e33-9059-812d67a5f383/tag/monolog', Logger::INFO));
Rollbar::init(&nbsp;&nbsp;&nbsp;&nbsp;array(&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'access_token' =&gt; '5a7e9c4897f341e3abc1*******',&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'environment' =&gt; 'development'&nbsp;&nbsp;&nbsp;&nbsp;));
$loggerMonolog-&gt;pushHandler(new RollbarHandler(Rollbar::logger(), Logger::INFO));
$loggerMonolog-&gt;addWarning('test logs');
$loggerMonolog-&gt;warning('warning text example');
$loggerMonolog-&gt;error('error text example');
$loggerMonolog-&gt;error('error text', array('session' =&gt; $_SESSION));
$loggerMonolog-&gt;info('info text example');
$loggerMonolog-&gt;info('info text', array('session' =&gt; $_SESSION));
$loggerMonolog-&gt;debug('debug text', array('session' =&gt; $_SESSION));
$loggerMonolog-&gt;info(json_encode(array('session' =&gt; $_SESSION)));
$loggerMonolog-&gt;addInfo('new message', array('session' =&gt; $_SESSION));

$loggerToSlack-&gt;warning('warning text example to slack &lt;!everyone&gt;');</pre></td></tr></tbody></table></div><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$loggerToSlack-&gt;info(json_encode(array('session' =&gt; $_SESSION)));

$dateFormat = "Y n j, g:i a";
$output = "%datetime% &gt; %level_name% &gt; %message% %context% %extra%\n";
$formatter = new LineFormatter($output, $dateFormat);
$streamFormatted = new StreamHandler($_SERVER["DOCUMENT_ROOT"] . '/formattedLog.log', Logger::DEBUG);
$streamFormatted-&gt;setFormatter($formatter);

$loggerFormatted = new Logger('loggerFormatted');
$loggerFormatted-&gt;pushHandler($streamFormatted);
$loggerFormatted-&gt;warning('warning text example');
$loggerFormatted-&gt;error('error text example');
$loggerFormatted-&gt;error('error text', array('session' =&gt; $_SESSION));
$loggerFormatted-&gt;info('info text example');
$loggerFormatted-&gt;info('info text', array('session' =&gt; $_SESSION));</pre></td></tr></tbody></table></div><br>Этот же код, но только более красиво оформленный, лежит здесь <noindex><a href="https://github.com/Resident234/bitrix.monolog.example/blob/master/index.php" target="_blank" rel="nofollow">https://github.com/Resident234/bitrix..../index.php</a></noindex><br><br><br>После установки monolog-adapter в init.php нужно прописать:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>require_once($_SERVER['DOCUMENT_ROOT'] . '/vendor/autoload.php');
\Bex\Monolog\MonologAdapter::loadConfiguration();

</pre></td></tr></tbody></table></div><br><br>monolog-adapter позволяет хранить конфиги monolog в .settings.php. Если воспользоваться этой возможностью, то вышележащий код можно переписать так:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>use Monolog\Logger;
use Monolog\Handler\StreamHandler;
use Monolog\Handler\BrowserConsoleHandler;
use Monolog\Formatter\LineFormatter;
use Monolog\Formatter\HtmlFormatter;
use Monolog\Formatter\ScalarFormatter;
use Monolog\Formatter\JsonFormatter;
use Monolog\Handler\RotatingFileHandler;
use Monolog\Handler\NativeMailerHandler;
use Monolog\Handler\SlackWebhookHandler;
use Monolog\Handler\LogglyHandler;
//use Monolog\Handler\RollbarHandler;
use Rollbar\Rollbar;
use Rollbar\Payload\Level;
use Rollbar\Monolog\Handler\RollbarHandler;


$loggerBitrix = \Monolog\Registry::getInstance('debug');
$loggerBitrix-&gt;info('Debug session', array(
&nbsp;&nbsp;&nbsp;&nbsp;'item_id' =&gt; 0,
&nbsp;&nbsp;&nbsp;&nbsp;'Data' =&gt; $_SESSION
));

$loggerToFile = \Monolog\Registry::getInstance('loggerToFile');
$loggerToBrowserConsole = \Monolog\Registry::getInstance('loggerToBrowserConsole');
$loggerToRotatingFile = \Monolog\Registry::getInstance('loggerToRotatingFile');
$loggerToNativeMailer = \Monolog\Registry::getInstance('loggerToNativeMailer');
$loggerToSlackWebhook = \Monolog\Registry::getInstance('loggerToSlackWebhook');

$loggerToRollbar = new Logger('loggerToRollbar');
$configRollbar = \Bitrix\Main\Config\Configuration::getInstance()-&gt;get('rollbar');
Rollbar::init(
&nbsp;&nbsp;&nbsp;&nbsp;array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'access_token' =&gt; $configRollbar["access_token"],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'environment' =&gt; $configRollbar['development']
&nbsp;&nbsp;&nbsp;&nbsp;)
);
$loggerToRollbar-&gt;pushHandler(new RollbarHandler(Rollbar::logger(), Logger::INFO));

$loggerToFileFormatted = \Monolog\Registry::getInstance('loggerToFileFormatted');
$loggerToAll = \Monolog\Registry::getInstance('loggerToAll');

$loggerToAll-&gt;addWarning('test logs settings all');
$loggerToAll-&gt;warning('warning text example settings all');
$loggerToAll-&gt;error('error text example settings all');
$loggerToAll-&gt;error('error text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;info('info text example settings all');
$loggerToAll-&gt;info('info text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;debug('debug text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;info(json_encode(array('session settings all' =&gt; $_SESSION)));
$loggerToAll-&gt;addInfo('new message settings all', array('session' =&gt; $_SESSION));

/*
monolog-adapter для работы с конфигами использует cascade, а у cascade, как я понял, отсутствует поддержка подобных методов:</pre></td></tr></tbody></table></div><div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>$handlerMail-&gt;setContentType('text/html');
$handlerInfoStream-&gt;setFilenameFormat('{date}-{filename}', 'Y/m/d');
*/</pre></td></tr></tbody></table></div><br>Конфиги в .settings.php :<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>'monolog' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;'value' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'formatters' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'NativeMailerFormatter' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Formatter\HtmlFormatter',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'StreamHandlerFormatter' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Formatter\LineFormatter',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"format" =&gt; "%datetime% &gt; %level_name% &gt; %message% %context% %extra%\n",
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"dateFormat" =&gt; "Y n j, g:i a"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'default' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\StreamHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'INFO',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'stream' =&gt; '/app.log'
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'debug_log' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Bex\Monolog\Handler\BitrixHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'DEBUG',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'event' =&gt; 'DEBUG',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'module' =&gt; ''
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'BitrixIblockHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Bex\Monolog\Handler\BitrixIblockHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'DEBUG',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'iblock_id' =&gt; 10,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'rotating_count_elements' =&gt; 5,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'rotating_count_days' =&gt; 2,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'notify_to_admin' =&gt; true
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'StreamHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\StreamHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'INFO',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'stream' =&gt; './loggerToFile.log'
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'StreamHandlerFormatted' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\StreamHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'DEBUG',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'stream' =&gt; './loggerToFileFormatted.log',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'formatter' =&gt; "StreamHandlerFormatter"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'BrowserConsoleHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\BrowserConsoleHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'RotatingFileHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\RotatingFileHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'INFO',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'maxFiles' =&gt; 5,
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'filename' =&gt; './logs/info.log',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'NativeMailerHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\NativeMailerHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'to' =&gt; 'root@localhost.com',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'subject' =&gt; 'monolog info',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'INFO',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'from' =&gt; "null@" . $_SERVER['SERVER_NAME'],
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'formatter' =&gt; "NativeMailerFormatter"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'SlackWebhookHandler' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'class' =&gt; '\Monolog\Handler\SlackWebhookHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'level' =&gt; 'INFO',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'webhookUrl' =&gt; "https://hooks.slack.com/services/T04NB7T81/BAC35BJT1/95pr8ZlfbvhXH1*******"
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggers' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'app' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('default'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'debug' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('debug_log'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToFile' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('StreamHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToFileFormatted' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('StreamHandlerFormatted'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToBrowserConsole' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('BrowserConsoleHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToRotatingFile' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('RotatingFileHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToNativeMailer' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('NativeMailerHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToSlackWebhook' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('SlackWebhookHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'loggerToAll' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'handlers' =&gt; array('debug_log', 'StreamHandler', 'StreamHandlerFormatted', 'BrowserConsoleHandler',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'RotatingFileHandler', 'NativeMailerHandler', 'SlackWebhookHandler', 'BitrixIblockHandler'),
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;),

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;'readonly' =&gt; false
),
'rollbar' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;'value' =&gt; array(
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'access_token' =&gt; '5a7e9c4897f341e3abc1be*******',
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'environment' =&gt; 'development'
&nbsp;&nbsp;&nbsp;&nbsp;)
),</pre></td></tr></tbody></table></div><br><br><br>Ещё я решил дополнить monolog-adapter и добавил возможность логирования в инфоблок<br><img src="https://image.prntscr.com/image/B3cAh566S7WQJSYUeEAyiQ.png" border="0" width="800" height="259" data-bx-image="https://image.prntscr.com/image/B3cAh566S7WQJSYUeEAyiQ.png" data-bx-onload="Y"><br><img src="https://image.prntscr.com/image/lQvmXl6VR9K3YZlJjgqMvw.png" border="0" width="708" height="652" data-bx-image="https://image.prntscr.com/image/lQvmXl6VR9K3YZlJjgqMvw.png" data-bx-onload="Y"><br><br><br><br>и показ уведомлений в админке:<br><img src="https://image.prntscr.com/image/1odnVN_YRfa6n3rc9AnwcQ.png" border="0" width="800" height="152" data-bx-image="https://image.prntscr.com/image/1odnVN_YRfa6n3rc9AnwcQ.png" data-bx-onload="Y"><br><br><br><br>Пример конфига:<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>'monolog' =&gt; array(
'value' =&gt; array(
'formatters' =&gt; array(
'StreamHandlerFormatter' =&gt; array(
'class' =&gt; '\Monolog\Formatter\LineFormatter',
"format" =&gt; "%datetime% &gt; %level_name% &gt; %message% %context% %extra%\n",
"dateFormat" =&gt; "Y n j, g:i a"
)
),
'handlers' =&gt; array(
...........
'BitrixIblockHandler' =&gt; array(
'class' =&gt; '\Bex\Monolog\Handler\BitrixIblockHandler',
'level' =&gt; 'DEBUG',
'iblock_id' =&gt; 10, //id инфоблока, в который будут складываться записи
'rotating_count_elements' =&gt; 5, //удалить все записи из инфоблока, кроме первых 'rotating_count_elements'
'rotating_count_days' =&gt; 2, // удалить элементы из инфоблока, которые старше 'rotating_count_days' дней
'notify_to_admin' =&gt; true //показ уведомлений администратору
),
),
'loggers' =&gt; array(
'app' =&gt; array(
'handlers' =&gt; array('default'),
),
'debug' =&gt; array(
'handlers' =&gt; array('debug_log'),
),
'loggerToFile' =&gt; array(
'handlers' =&gt; array('StreamHandler'),
),
'loggerToFileFormatted' =&gt; array(
'handlers' =&gt; array('StreamHandlerFormatted'),
),
'loggerToBrowserConsole' =&gt; array(
'handlers' =&gt; array('BrowserConsoleHandler'),
),
'loggerToRotatingFile' =&gt; array(
'handlers' =&gt; array('RotatingFileHandler'),
),
'loggerToNativeMailer' =&gt; array(
'handlers' =&gt; array('NativeMailerHandler'),
),
'loggerToSlackWebhook' =&gt; array(
'handlers' =&gt; array('SlackWebhookHandler'),
),
'loggerToAll' =&gt; array(
'handlers' =&gt; array('debug_log', 'StreamHandler', 'StreamHandlerFormatted', 'BrowserConsoleHandler',
'RotatingFileHandler', 'NativeMailerHandler', 'SlackWebhookHandler', 'BitrixIblockHandler'),
),&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;)
&nbsp;&nbsp;&nbsp;&nbsp;),
&nbsp;&nbsp;&nbsp;&nbsp;'readonly' =&gt; false
),`</pre></td></tr></tbody></table></div><br>Пример использования :<div class="blog-post-code" title="Код"><table class="blogcode"><tbody><tr><td><pre>use Monolog\Logger;
$loggerToAll = \Monolog\Registry::getInstance('loggerToAll');$loggerToAll-&gt;addWarning('test logs settings all');
$loggerToAll-&gt;warning('warning text example settings all');
$loggerToAll-&gt;error('error text example settings all');
$loggerToAll-&gt;error('error text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;info('info text example settings all');
$loggerToAll-&gt;info('info text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;debug('debug text settings all', array('session' =&gt; $_SESSION));
$loggerToAll-&gt;info(json_encode(array('session settings all' =&gt; $_SESSION)));
$loggerToAll-&gt;addInfo('new message settings all', array('session' =&gt; $_SESSION));

</pre></td></tr></tbody></table></div><br><br>Я послал pull-request в репозиторий monolog-adapter <noindex><a href="https://github.com/bitrix-expert/monolog-adapter/pull/8" target="_blank" rel="nofollow">https://github.com/bitrix-expert/monol...ter/pull/8</a></noindex> , но пока его не приняли (и не знаю, примут ли вообще), моими дополнениями можно воспользоваться так:<br>Скачать форкнутую репу <noindex><a href="https://github.com/Resident234/monolog-adapter/tree/loggingtoiblock" target="_blank" rel="nofollow">https://github.com/Resident234/monolog...ngtoiblock</a></noindex> , именно ветку loggingtoiblock <br>Слить папку <noindex><a href="https://github.com/Resident234/monolog-adapter/tree/loggingtoiblock/src" target="_blank" rel="nofollow">src</a></noindex> из репы с этой папкой:<br><img src="https://image.prntscr.com/image/WKQJysu5TMO_zvolDKoLBQ.png" border="0" width="282" height="82" data-bx-image="https://image.prntscr.com/image/WKQJysu5TMO_zvolDKoLBQ.png" data-bx-onload="Y"><br>Выполнить composer dump-autoload --optimize<br><br><br>Мои дополнения состоят из трёх файлов <noindex><a href="https://github.com/bitrix-expert/monolog-adapter/pull/8/files" target="_blank" rel="nofollow">https://github.com/bitrix-expert/monol...ll/8/files</a></noindex> , в существующие файлы <noindex><a href="https://github.com/bitrix-expert/monolog-adapter" target="_blank" rel="nofollow">https://github.com/bitrix-expert/monolog-adapter</a></noindex> изменения не вносились.<br><br><br>Надеюсь, возможность логирования в инфоблок кому-нибудь пригодится.<br>Удачного дня.<br><br><br></div>

Некоторые дополнения есть в этом комментарии https://dev.1c-bitrix.ru/community/webdev/user/245661/blog/29017/?commentId=108659#com108659