
Simple example - attach color picker widget to an input tag ([open](https://github.com/NC22/HTML5-Color-Picker/blob/master/examples/attach_to_input.html))

Most of init config options

     var colorPickerT = new KellyColorPicker({ 
         place : 'test-color-picker-triangle',    
         input : 'test2',  
         size : 150, 
         color : '#ffffff',
         method : 'triangle',
         input_color : false, // or inputColor (sice v1.15)
         input_format : 'mixed', // or inputFormat (since v1.15)
         alpha : 1,
         alpha_slider : false, // or alphaSlider (since v1.15)
         colorSaver : false,
         resizeWith : true, // auto redraw canvas on resize window
         userEvents : { change : function(self) {
            // set background color for 'input' to current color of color picker
            if(self.getCurColorHsv().v < 0.5){
                self.getInput().style.color = "#FFF";
            } else {
                self.getInput().style.color = "#000";
            }

            self.getInput().style.background = self.getCurColorHex();   
        }}
    );

Options description<br>


**place** (required) - Id or DomElement - container for canvas element or canvas element<br>
**size** side size in pixels of canvas output. Widget has square form if alpha block is disabled. (200 by default)<br>
**color** initial color in hex format (accepts short format like "fff", "#fff") or in format "rgb(r, g, b)" or "rgba(r, g, b, a)" (#ffffff by default)<br>
**method** show method for set saturation and volume (brightness)<br>

- _triangle_ triangle selector for saturation and volume
- _quad_ square selector for saturation and volume (default)

**input** Id or DomElement - input element. Sync with color picker current color in hex format (default not setted)<br>
**inputColor** set css option background-color for input element by current selected color (default true)<br>
**inputFormat** set output format for input element : hex or rgba or mixed (default) - show as hex if alpha channel isnt set) (>= v0.9)<br>
**colorSaver** enable color selectors from left and right side of color wheel (default false) (>= v1.15)<br>
**resizeWith** if true - redraw canvas on window.resize event. Can be setted specifed DOM element to inherit width \ height from it (width by smaller side of element or by side setted by **resizeSide** - "height" or "width") (default false) (>= v1.15)<br>
**methodSwitch** if true - show switch method button (default false) (>= v1.15)<br>
**changeCursor** if false - disable updating cursor style, may be helpfull for compatibility reasons (default true) (>= v1.15)<br> 
**userEvents** array of user callbacks as _id : callback_<br> 
**alpha** - float value from 0 to 1 - base value for alpha.  (1 by default) (>= v0.9)<br>
**alphaSlider** - boolean - show transparency slider (false by default) (>= v0.9)<br>

All possible events

    var events = { 
        updateinput : function(handler, input, manualEnter) {},
        change : function(handler) {}, 
        mousemoveh : function(event, handler, dot) {}, 
        mouseuph : function(event, handler, dot) {}, 
        mousemovesv : function(event, handler, dot) {}, 
        mouseupsv : function(event, handler, dot) {}, 
        mousemoverest : function(event, handler, dot) {}, 
        mouseupalpha : function(event, handler, dot) {}, 
        mousemovealpha : function(event, handler, dot) {}, 
        setmethod : function (handler, newMethod) {},
        selectcolorsaver : function (handler, colorSaverObj) {},
    };

Where

_change_ calls when color changed (by input or by set color in color picker)

_setmethod_ calls when display style changed (from 'triangle' to 'quad' or back) (>= v1.15)

- _handler_ pointer KellyColorPicker
- _newMethod_ new method name ('triangle' or 'quad')

_selectcolorsaver_ calls on change selected colorsaver (>= v1.15)

- _handler_ pointer KellyColorPicker
- _colorSaverObj_ selected colorsaver object

_updateInput_ calls on update color before update value in input element. If user event 'updateinput' is setted and return false - prevent update input value by default updateInput method behavior (>= v0.91)

- _handler_ pointer KellyColorPicker
- _input_ input domElement
- _manualEnter_ return true if input value is changed manualy (typed in 'input' element)

_mousemoverest_ move cursor in canvas element

- _event_ original mousemove event 
- _handler_ pointer KellyColorPicker
- _dot_ point where mouse pointer is now (local coordinats)

_mousemoveh_ hue; drag cursor event

- _event_ original mousemove or touchmove event 
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mouseuph_ hue; drag cursor event end

- _event_ original mouseup or touchend event
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mousemovesv_ saturation and volume selector; drag cursor event

- _event_ original mousemove or touchmove event 
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mouseupsv_ saturation and volume selector; drag cursor end

- _event_ original mouseup or touchend event
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mousemovealpha_ transparency slider; drag cursor event (>= v0.9)

- _event_ original mousemove or touchmove event 
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_mouseupalpha_ transparency slider; drag cursor end (>= v0.9)

- _event_ original mouseup or touchend event
- _handler_ pointer KellyColorPicker
- _dot_ point from original event (local coordinats)

_dot_ variable format - _{x : value, y : value};_ <br>

Public methods for object KellyColorPicker<br>

.setColorByHex(hex) | setColor(color) - set current color in format of **color** option (synonym setColor added since version 1.19)<br>
.setColorForColorSaver(color, side) - set color for color selector (if enabled by **colorSaver**), where side - "left" or "right", color - color in format of **color** option<br> 
.setColorSaver(side) - select color button where side - "left" or "right"<br>
.getColorSaver(side) - get color button object where side - "left" or "right" (if side = false - get current selected button)<br>
.addUserEvent(eventKey, event) - add user callback. eventKey - event id, event - callback function<br> .removeUserEvent(eventKey) - remove user event.  eventKey - event id<br>
.getCanvas() - return DOM element canvas. If browser not support HTML5, return false<br>
.getCtx() - return canvas context for .getCanvas(). If browser not support HTML5, return false<br>
.getInput() - return DOM element if setted, else return false<br>
.getSvFig() - return SVFig object (see test_create_and_destroy.html in folder 'examples')<br>
.getSvFigCursor() - return SvFigCursor object (see test_create_and_destroy.html in folder 'examples')<br>
.getWheel() - return Wheel object (see test_create_and_destroy.html in folder 'examples')<br>
.getWheelCursor() - return WheelCursor object (see test_create_and_destroy.html in folder 'examples')<br>
.getCurColorHsv() - return current color in HSV format. Return array {h : var, s : var, v : var};<br>
.getCurColorRgb() - return current color in RGB format. Return array  {r : var, g : var, b : var};<br>
.getCurColorHex() - return current color in HEX format. Return string<br>
.getCurColorRgba() - return current color in RGBA format. Return array {r : var, g : var, b : var, a : var}; (>= v0.9)<br>
.getCurAlpha - return current alpha channel value (>= v0.9)<br>
.setAlpha(newAlpha) - set new value for alpha channel value (>= v0.9)<br>

.updateView(dropBuffer) - redraw canvas. Set dropBuffer = true if you want to applay changes for SvFig, SvFigCursor, Wheel or WheelCursor size<br>
.resize(newSize) - change widget (canvas) size (in pixels)<br>
.destroy() - delete element, remove all events<br>

Post me email (torrenttvi[dog]gmail.com) if you find any mistakes in translation (English is not my native language)