> Recent days, I mainly focus on jquery functions and javascript extends. Record some best practice here.

+    $.extends to extend jquery method.
```javascript
/**
 * Expand Jquery method to support method attrData function from Fred.
 * For example:
 * <div id="mainDiv" attr-test="value"> this is a div </div>
 * <script type=text/javascript>
 *    $(function(){
 *         //"value"
 *         console.log($("#mainDiv").attrData("test"));
 *         //Change attribute attr-test to "other"
 *         $("#mainDiv").attrData("test","other");
 *         //<div id="mainDiv" attr-test="value" attr-fuc="new function"> this is a div </div>
 *         $("#mainDiv").attrData("fuc","new function");
 *    });
 * </script>
 */
(function($){
    $.fn.extend({
        attrData : function(attr,value){
            if(arguments.length == 0){
                var obj = {};
                $(this).each(function(){
                    $.each(this.attributes,function(){
                        if(this.specified && this.name.match(/attr\-.*/)){
                            obj[this.name.replace(/attr\-(.*)/,"$1")] = this.value;
                        }
                    });
                });
                return obj;
            }else if(arguments.length == 1){
                var str = null;
                $(this).each(function(){
                    $.each(this.attributes,function(){
                        var re = new RegExp("attr\\-" + attr);
                        if(this.specified && this.name.match(re)){
                            str = this.value;
                        }
                    });
                });
                return str;
            }else if(arguments.length == 2){
                $(this).attr("attr-"+attr,value);
            }
        }
    })
})(jQuery);
```
+    $.expr to extend jquery selector.
