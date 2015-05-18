KellyColorPicker

Simple example - attach color picker widget to an input tag ([open](https://github.com/NC22/HTML5-Color-Picker/blob/master/examples/attach_to_input.html))

All posible init config options

     var colorPickerT = new KellyColorPicker({ 
         place : 'test-color-picker-triangle',    
         input : 'test2',  
         size : 150, 
         color : '#ffffff',
         method : 'triangle',
         input_color : false,
         userEvents : { change : function(self) {
            // set background color of input to current color of color picker
            if(self.getCurColorHsv().v < 0.5){
                self.getInput().style.color = "#FFF";
            } else {
                self.getInput().style.color = "#000";
            }

            self.getInput().style.background = self.getCurColorHex();   
        }}
    );

Parametrs description<br>

**place** (required) - Id or DomElement - container for canvas element or canvas element<br>
**size** side size in pixels. Widget has quad form. (200 by default)<br>
**color** begin color in hex format (#ffffff by default)<br>
**method** show method for set saturation and volume (brightness)<br>

- _triangle_ triangle selector for saturation and volume
- _quad_ square selector for saturation and volume (default)

**input** Id or DomElement - input element. Sync with color picker current color in hex format (default not setted)<br>
**input_color** set css option background-color for input element by current selected color (default true)<br>
**userEvents** array of user callbacks as _id : callback_<br> 

All possible events

    var events = { 
        change : function(self) {}, 
        mousemoveh : function(event, handler, dot) {}, 
        mouseuph : function(event, handler, dot) {}, 
        mousemovesv : function(event, handler, dot) {}, 
        mouseupsv : function(event, handler, dot) {}, 
        mousemoverest : function(event, handler, dot) {}, 
    };

Where

_change_ calls when color changed (by input or by set color in color picker)

_mousemoverest_ move cursor in canvas element

- _event_ original mousemove event 
- _handler_ pointer KellyColorPicker
- _dot_ point where mouse pointer is now (local coordinats)

_mousemoveh_ hue drag cursor event

- _event_ original mousemove or touchmove event 
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mouseuph_ hue drag cursor event end

- _event_ original mouseup or touchend event
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mousemovesv_ saturation and volume selector drag cursor event

- _event_ original mousemove or touchmove event 
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mouseupsv_ saturation and volume selector drag cursor end

- _event_ original mouseup or touchend event
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_dot_ variable format - _{x : value, y : value};_ <br>

Public methods for object KellyColorPicker<br>

.setColorByHex(hex) - set current color by hex string<br>
.addUserEvent(eventKey, event) - add user callback. eventKey - event id, event - callback function<br> .removeUserEvent(eventKey) - remove user event.  eventKey - event id
.getCanvas() - return DOM element canvas. If browser not support HTML5, return false
.getCtx() - вернёт объект двумерного контекста для this.getCanvas. В случае если браузер не поддерживает HTML5, возвращает false
.getInput() - возвращает DOM объект input, если задан, иначе false
.getSvFig() - возвращает объек - фигура выбора saturation \ volume
.getSvFigCursor() - получить объек - курсор фигуры выбора saturation \ volume
.getWheel() - получить объект - кольцо hue. доступные параметры см. в примерах
.getWheelCursor() - получить объект - курсор кольца hue. доступные параметры см. в примерах
.getCurColorHsv() - возвращает текущий цвет в формате HSV . Возвращает массив {h : var, s : var, v : var};
.getCurColorRgb() - возвращает текущий цвет в формате RGB . Возвращает массив {r : var, g : var, b : var};
.getCurColorHex() - возвращает текущий цвет в формате HEX . Возращает строку
.updateView(dropBuffer) - перерисовать виджет. Выставить dropBuffer = true если необходимо применить изменения размеров элементов виджета
.resize(newSize) - изменить размер виджета на newSize (в пикселях)
.destroy() - удалить элемент и объект, завершить все обработчики событий

Пример масштабирования объекта и кастомизации пропорций

colorPickerQ.getWheel().width += 6; // задаем размер кольца на 6 пикселей шире
colorPickerQ.getSvFigCursor().radius += 2; // задаем радиус курсора sv на 2 пикселя больше
colorPickerQ.getWheelCursor().height += 2; // высота прямоугольного курсора для кольца h
colorPickerQ.resize(colorPickerQ.getCanvas().width + 100);  // обновляем виджет и делаем его больше на 100 пикселей
// если не нужно выполнять масштабирование. Тогда можно использовать colorPickerQ.updateView(true);

Примеры масштабирования \ редактирования \ удаления объекта представлены здесь

Известные ограничения и замечания по IE :

    нельзя кастомизировать стандартный курсор через data-uri (при наведении sv панел задается стандартный crosshair)

Если браузер не поддерживает HTML5, блок place не изменяется, остается только валидатор input'a если он задан. сохраняется событие change при изменении input'a


Post me email (torrenttvi[dog]gmail.com) if you find any mistakes in translation (English is not my native language)