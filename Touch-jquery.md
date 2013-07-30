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
```javascript
/**
 * Expand Jquery selector to support :attrAttribute(key,value) to do filter from Fred
 * For example
 * <div attr-test="true" >
 *      this is first
 * </div>
 * <div attr-test="true">
 *      this is second;
 * </div>
 * <div attr-test="false">
 *      this is third
 * </div>
 * <script type=text/javascript>
 *    $(function(){
 *        //choose the third one
 *        console.log($("div:attrAttribute(test,false)"));
 *        //choose the first and second
 *        console.log($("div:attrAttribute(test,true)"));
 *        //choose all three
 *        console.log($("div:attrAttribute(test)"));
 *    });
 * </script>
 */
(function($){
    $.extend($.expr[':'],{
        attrAttribute : function(elem,index,meta){
            if(meta.length == 4 && typeof meta[3] != "undefined"){
                var property = meta[3].split(",");
                if(property.length > 1){
                    var attrProperty = "attr-" + property[0];
                    return $(elem).attr(attrProperty) == property[1];
                }else{
                    var attrProperty = "attr-" + meta[3];
                    return typeof $(elem).attr(attrProperty) != "undefined";
                }
            }
            return false;
        }
    })
})(jQuery);
```