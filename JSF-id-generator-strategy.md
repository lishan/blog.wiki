What's jsf component id?
---
jsf ids are used in components taglibs like h and composite.Refer to this page [JSF docs](http://docs.oracle.com/cd/E17802_01/j2ee/javaee/javaserverfaces/2.0/docs/pdldocs/facelets/index.html) to see all tags here.

When we need jsf id?
---
Have you ever met this problem that the page said you must give an id to specific component especially our own develop component like nib:ajaxCommandLink?
You use render attribute in an ajax component to re-render a section but unfortunately the id not found.So you must know more about how the jsf generate ids.
The Core interface you need care about
NamingContainer interface In jsf generating ids,using the colon to separate parent and child id. You can see all like test:test1:test2 id in our page.
UniqueIdVendor interface has a method createUniqueId for generating component id. You can see details corresponding a specific component create unique id.
All the implementation for these two interfaces contain UINamingContainer, UIViewRoot, UIData, UIForm. Next discuss details for them one by one.

UIData & UIForm
---
UIForm stands for form.all the sub-component for UIForm will be prefix with the UIForm table id.If not,jsf will give the id generated automatically.
UIData stands for datatable. As to lines. every line component will have prefix not only for datatable id,but the line number,like 0,1 etc. It's quite like ui:repeat generating html component id.We'll talk below.

UINamingContainer
---
There are two sub-classes for this class UIRepeat and CompositeImpl.

+UIRepeat & c:foreach
UIRepeat and c:foreach have many differences. And here we talk about UIRepeat is a jsf component so typically you can use rendered attribute to control whether it's displayed in pages.And for id,jsf will give an iterator in UIRepeat
generated components.For example.
```xhtml
<ui:repeat value="#{testBean.items}" var="item" id="test">
       <h:inputText id="test1" value="item"/>
</ui:repeat>
```
You can see the generating id like test:0:test1,test:1:test1. But for c:foreach, it cannot give this iterator so you must code all by yourself. In conclusion, it's highly recommended using UI:Repeat. 
>There has comments here. Nowadays, I find c taglib is runing before f:event preRenderView and maybe it has some problems compared with ui:repeat. However, there has a real case for c:foreach pointing out.
> When composite in ui:repeat, if composite has an generated id in iterator and status index, there will cause errors. But not for c:foreach.

+c taglib
If you often do with c:if and c:choose tags, you maybe find it not work especially in composite and complex scene. So the component rendered attribute can give you a hand. You can think you logic can be accomplish by using rendered.
+composite
In designing composite, we often set id is an attribute and required. However, If you don't give a composite id, jsf will flag all of the child elements for composite.

Render
---
Work with <nib:ajaxCommandLink> or <f:ajax>, the render to flag you want to rendered section. It has two ways to write the id.
+From root
like :test:test1, the first colon is to demonstrate it search from root;
+Relative
like test, you must care about this, all the components out of this container will not be chosen,please in from root way instead.
```xhtml
<compositeComponent id="test">
           <h:commandLink>
                     <f:ajax render><!-- You can render all the component in test,use from root to test2-->
           </h:commandLink>
</compositeComponent>
<h:form id="test2"/>
```

Appendix
---
```xhtml
<composite id="composite">
            <nib:div id="div1"/><!-- id is composite:div1 -->
            <nib:div id="div2">
                      <h:inputText id="text1"/><!-- id is composite:text1, has no div2 -->
            </nib:div>
            <ui:repeat>
                       <h:outputText id="text2"><!-- id is composite:"jsf_generate_for_ui_repeat":0:text2, so cannot be chosen one line –>
            </ui:repeat>
</composite>
```