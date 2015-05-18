Example

Attach color picker widget to an input tag ([open](https://github.com/NC22/HTML5-Color-Picker/blob/master/examples/attach_to_input.html))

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

Parametrs description

place (required) - Id or DomElement - container for canvas element or canvas element
size side size in pixels. Widget has quad form. (200 by default)
color begin color in hex format (#ffffff by default)
method show method for set saturation and volume (brightness)

    triangle  triangle selector for saturation and volume
    quad  square selector for saturation and volume (default)

input Id or DomElement - input element. Sync with color picker current color in hex format (default not setted)
input_color set css option background-color for input element by current selected color (default true)
userEvents array of user callbacks as id - callback. 

All possible events

    var events = { 
        change : function(self) {}, 
        mousemoveh : function(event, handler, dot) {}, 
        mouseuph : function(event, handler, dot) {}, 
        mousemovesv : function(event, handler, dot) {}, 
        mouseupsv : function(event, handler, dot) {}, 
        mousemoverest : function(event, handler, dot) {}, 
    };

Где в соответствии с идентификатором события

change любое изменение цвета KellyColorPicker (вызов при инициализации начального цвета тоже учитывается)
mousemoverest перемещение мыши над виджетом

    event оригинал события mousemove
    handler указатель на KellyColorPicker
    dot точка в которой на данный момент находится указатель в локальных координатах

mousemoveh выполнение действия по выбору тона h

    event оригинал события mousemove или touchmove
    handler указатель на KellyColorPicker
    dot точка из оригинала события в локальных координатах

mouseuph выполнение действия по выбору тона h завершено

    event оригинал события mouseup или touchend
    handler указатель на KellyColorPicker
    dot точка из оригинала события в локальных координатах

mousemovesv выполнение действия по выбору s и v

    event оригинал события mousemove или touchmove
    handler указатель на KellyColorPicker
    dot точка из оригинала события в локальных координатах

mouseupsv выполнение действия по выбору s и v завершено

    event оригинал события mouseup или touchend
    handler указатель на KellyColorPicker
    dot точка из оригинала события в локальных координатах

Точка dot имеет формат {x : value, y : value};

Методы обекта KellyColorPicker

.setColorByHex(hex) - задать выбранный цвет в формате hex
.addUserEvent(eventKey, event) - добавить пользовательское событие в по идентификатору eventKey (см. выше) event - пользовательская функция .removeUserEvent(eventKey) - удалить пользовательское событие по идентификатору
.getCanvas() - возвращает DOM объект canvase. В случае если браузер не поддерживает HTML5, возвращает false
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
