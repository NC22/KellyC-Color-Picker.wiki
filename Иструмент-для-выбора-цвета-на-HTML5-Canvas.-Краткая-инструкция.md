Последнюю стабильную версию виджета всегда можно скачать [здесь](https://github.com/NC22/HTML5-Color-Picker/tags) (клик по "zip")

Далее необходимо подключить виджет к странице:

	<script src="html5kellycolorpicker.min.js"></script>

Использование

HTML

        <canvas id="picker"></canvas>
        <input id="color"> 

JavaScript

        new KellyColorPicker({place : 'picker', input : 'color', size : 150});

[Готовый пример минимальной странички](https://github.com/NC22/HTML5-Color-Picker/blob/master/examples/attach_to_input.html)
