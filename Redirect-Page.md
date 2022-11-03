# GoC Web Template Samples - Redirect
    
[Web Template Documentation (GCPedia)](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/JavaTemplates/wikis/home)

You have been redirected to this page from a sample page.  
This feature is executed after a user clicks a link exiting the current secured site/session and has selected to continue with the redirect.  
**To return to the Web Templates Samples, please click the *back* button on your browser**

## How it works
After the "Yes" button been clicked on the modal window or if <code class="wb-prettify">DisplayModalWindow</code> is set to false:  

- The user will first be redirected to the url set in <code class="wb-prettify">"LeavingSecureSiteWarning.URL"</code>
- The info on the link that was originally clicked is part of the querystring
- This page/action should be invisible to the user.
- This page/action is there to execute any clean up code your application requires.  If no special cleanup is necessary, a basic page/action is provided by the Web Template library.
- Once executed this page redirects the user to the url of the clicked link

Se below for a quick overview of how to use this feature.  Fore more information, consult the LeavingSecureSite sample of the JSP or JSF projects (it should be the page that brought you here).


## JSP/Struts - How to use:

A Struts action called **leavesecuresiteredirect.action** (action class **goc.webtemplate.component.jsp.LeaveSecureSiteAction**) is provided by the Web Template library to deal with the redirect. 

### Site-wide, in cdn.properties

You can enable the **LeavingSecureSiteWarning** feature in the file goc.webtemplate.global.config.**cdn.properties** by setting the following properties:

```
# GoC Web Template Leaving Secure Site Warning Global Config Values
leavingsecuresitewarning.enabled=true
leavingsecuresitewarning.redirecturl=leavesecuresiteredirect.action
leavingsecuresitewarning.excludeddomains=www.esdc.gc.ca,www.jobbank.gc.ca,www.readseal.ca
leavingsecuresitewarning.displaymodalwindow=true
```

**NOTE:** Custom message can only be specified programatically.

### For a page, programatically.

You can enable the **LeavingSecureSiteWarning** feature programatically:

```Java
public class LeaveSecureSiteSampleBean extends DefaultTemplateCoreBean {

    @Override
    public void onWebTemplateInitialize() {
        LeavingSecureSiteWarning lssw = new LeavingSecureSiteWarning();

        lssw.setEnabled(true);
        lssw.setMessage("You are about to leave a secure site, do you wish to continue?");
        lssw.setRedirectUrl("leavesecuresiteredirect.action");
        lssw.setExcludedDomains("www.esdc.gc.ca,www.jobbank.gc.ca,www.readseal.ca");
        lssw.setDisplayModalWindow(true);
        
        this.setLeavingSecureSiteWarning(lssw);
    }
}
```

## JSF - How to use:

A managed bean called l**eavesecuresiteredirectbean** is provided by the Web Template library to deal with the redirect. To invoke it:

### Creating the redirect page

To handle the redirects of this feature, you can create a xhtml page (e.g. named leavesecuresiteredirect.xhtml) with the following contents:

```HTML
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" 
	  xmlns:ui="http://java.sun.com/jsf/facelets" 
      xmlns:h="http://java.sun.com/jsf/html" 
      xmlns:f="http//java.sun.com/jsf/core">
	<f:metadata>
		<f:event type="preRenderView" listener="#{leavesecuresiteredirectbean.doRedirect()}" />
	</f:metadata>
</html>
```

### Site-wide, in cdn.properties

You can enable the **LeavingSecureSiteWarning** feature in the file goc.webtemplate.global.config.**cdn.properties** by setting the following properties:

```
# GoC Web Template Leaving Secure Site Warning Global Config Values
leavingsecuresitewarning.enabled=true
leavingsecuresitewarning.redirecturl=leavesecuresiteredirect.xhtml
leavingsecuresitewarning.excludeddomains=www.esdc.gc.ca,www.jobbank.gc.ca,www.readseal.ca
leavingsecuresitewarning.displaymodalwindow=true
```

**NOTE:** Custom message can only be specified programatically.

### For a page, programatically.

You can enable the **LeavingSecureSiteWarning** feature programatically:

```Java
public class LeaveSecureSiteSampleBean extends DefaultTemplateCoreBean {

    @Override
    public void onWebTemplateInitialize() {
        LeavingSecureSiteWarning lssw = new LeavingSecureSiteWarning();

        lssw.setEnabled(true);
        lssw.setMessage("You are about to leave a secure site, do you wish to continue?");
        lssw.setRedirectUrl("leavesecuresiteredirect.xhtml");
        lssw.setExcludedDomains("www.esdc.gc.ca,www.jobbank.gc.ca,www.readseal.ca");
        lssw.setDisplayModalWindow(true);
        
        this.setLeavingSecureSiteWarning(lssw);
    }
}
```
