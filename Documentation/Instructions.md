# Web Pages Instructions

> **Note:** All ESDC internal web pages **MUST** use the ESDC sub theme.

## New pages
### For Spring applications
* Create a new .html file under the **src/main/webapp** directory
* The new html file should have the following content as a base starting point

``` xml
    <!DOCTYPE html>
    <html xmlns:th="http://www.thymeleaf.org" xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout" layout:decorate="~{my-template-name}"> 
    <head>
    </head>
    <body>
	<section layout:fragment="content"> 
	</section> 
    </body>
    </html>
```

* Replace **&lt;my-template-name&gt;** with one of the following layouts:
  * application-leftmenu-master-template
  * application-master-template
  * bilingualerror-master-template
  * leftmenu-master-template
  * master-template
  * splash-template
  * transactional-leftmenu-master-template
  * transactional-master-template
  * unilingualerror-master-template

* If the default look and feel is not sufficient, then in the html tag, insert your custom UI bean declaration within, like the following, if for example your custom UI bean is named "mycustombean"

``` xml
    <!DOCTYPE html>
    <html xmlns:th="http://www.thymeleaf.org" xmlns:layout="http://www.ultraq.net.nz/thymeleaf/layout" layout:decorate="~{my-template-name}" th:with="goctemplateclientbean=${@mycustombean}"> 
    <head>
    </head>
    <body>
	<section layout:fragment="content"> 
	</section> 
    </body>
    </html>
```
* You must map the URL to the view in the MainController. Suppose your page is called MyPage.html, the following will demonstrate the code that needs to be part of the controller:

``` java
    @GetMapping("/MyPage")
    public String MyPage() {
	return "MyPage";
    }
```

* You must also create your custom bean class in the **src/main/java** directory, and the class must inherit the **goc.webtemplate.component.spring.BaseCoreBean** class
* The name of the bean (in this example mycustombean) must also be declared so it is visible to the application. The bean name and scope can be declared using annotation directly on the class file, in this example it would be as follows:

``` java
    import goc.webtemplate.component.spring.BaseCoreBean;
	import org.springframework.stereotype.Component;
	
    @Component(value = "mycustombean")
    public class MyCustomBean extends BaseCoreBean {
        // class content goes here
    }
```

* Refer to the provided sample pages for more details

### For JSP applications

* The JSP web template package utilized JSP, Struts2 and Tiles to achieve the proper routing and template mechanism
* First declare a new Action in the **struts.xml** configuration file under the **src/main/resources** directory
* The action result for the new action must point to a Tiles definition that is defined in the **tiles.xml** configuration under the **src/main/webapp/WEB-INF** directory
* The tiles.xml configuration file already have layouts defined corresponding to each of the master template file offered as following
  * gocWebTemplateLayout
  * gocWebTemplateLeftMenuLayout
  * gocWebTemplateTransactionalLayout
  * gocWebTemplateTransactionalLeftMenuLayout
  * gocWebTemplateTransactionalLeftMenuLayout
  * gocWebTemplateApplicationLeftMenuLayout
  * gocWebTemplateUnilingualErrorLayout
  * gocWebTemplateBilingualErrorLayout
  * splashPageTemplateLayout
* Your new Tiles definition must extend one of the master layout mentioned above with example as following

``` xml
        <definition name="your_tile_def_name" extends="gocWebTemplateLayout">
            <put-attribute name="title" value="your_custom_title_here" />
            <put-attribute name="body" value="your_custom_content_page.jsp" />
        </definition>
```

* The definition name will be used in the Action Result, and for the body attribute replace it with the filename of your custom content JSP page. This JSP page must be created under the **src/main/webapp** directory
* If the default look and feel is not sufficient, then you can add a **beaninit** attribute, pointing to a custom JSP page where it will contain your custom UI bean declaration

``` xml
<put-attribute name="beaninit" value="customuibean.jsp" />
```

* The content of this JSP page will as follow:

``` xml
    <%@ taglib="/struts-tags" prefix="s" %>
    < s:bean name="goc.webtemplate.jsp.custombean.MyCustomBean" var="goctemplateclientbean">
        <s:param name="request" value="#request.servletrequest" />
    </s:bean>
```

* The only part that is different is the bean name, as that would point to the full class path of your custom UI bean class declared under the **src/main/java** directory
* The custom UI bean class must inherit the **goc.webtemplate.component.jsp.BaseCoreBean** class

``` java
    import goc.webtemplate.component.jsp.BaseCoreBean;

    public class MyCustomBean extends BaseCoreBean {
        // class content goes here
    }
```

* Refer to the provided sample pages for more details

## Existing pages
To implement the Web Template for your existing pages, the following changes are required

### For Spring applications
* change your .html page so that the template attribute in your root html tag uses one of the four template files provided as part of the package
* extract your page content and place it in a &lt;section layout:fragment="content"&gt;.....&lt;/section&gt; section of the .html page
* ensure that the cdn.properties file (in the goc.webtemplate.global.config package) is included in your src directory
* ensure all master template files and the Static Fallback Files (in case where javascript is turned off or CDN is not available) are included

### For JSP applications

* your existing application will be required to use the Struts2 and Tiles framework
* ensure that the cdn.properties file (in the goc.webtemplate.global.config package) is included in your src/main/resources directory
* ensure that all the mandatory sections in the struts.xml, tiles.xml and web.xml are included in your existing application
* your existing content page will be identified in tiles.xml as part of the "body" attribute in the <put-attribute> element
* ensure all four master template files and the Static Fallback Files (in case where javascript is turned off or CDN is not available) are included
